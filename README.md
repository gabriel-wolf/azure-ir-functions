# Azure IR Function Apps

![Status](https://img.shields.io/badge/Status-In_Production-success)
![Scope](https://img.shields.io/badge/Protected_Identities-140k%2B_Users-informational)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0062AD)
![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-5E5E5E)
![Azure Key Vault](https://img.shields.io/badge/Azure_Key_Vault-0078D4)
![ServiceNow](https://img.shields.io/badge/ServiceNow-293E40)

> **Author:** Gabriel Wolf

## Overview

This Python service runs on Azure Functions and supports enterprise security teams through account verification, incident containment, and access restoration. It integrates an enterprise account system with Microsoft Entra ID, ServiceNow, and Microsoft Graph.

Before changing an account, the service verifies that the account system and the directory identify the same user. It tracks account changes, tickets, and notifications separately so responders can see which steps succeeded when a downstream service fails.

## System architecture

Two HTTP functions share one account handler. The account management function exposes lookup and update operations. The automated response function adds detection filtering, policy decisions, and notifications. It calls the shared handler in process, so both workflows use the same identity checks and account update logic.

```mermaid
flowchart TD
    Tools["Account management tools"] --> Direct
    Alerts["Security automation"] --> Response

    subgraph App["Azure Functions"]
        Direct["Account management"] --> Handler["Shared account handler"]
        Response["Automated response"] -->|Verified lookup| Handler
        Response --> Policy["Evaluate response policy"]
        Policy -->|Approved live action| Handler
        Handler --> Verify["Verify identity"]
        Handler -->|Verified update| Write["Apply account change"]
    end

    Verify --> Accounts["Enterprise account system"]
    Verify --> Directory["Microsoft Entra ID via Graph"]
    Write --> Accounts
    Write -->|Successful disable with ticketing enabled| Tickets["ServiceNow"]
    Response -->|Notifications| Mail["Microsoft Graph Mail"]
    Vault["Azure Key Vault"] -.-> Handler
```

The response function builds an Azure Functions request in memory. Calling the handler directly avoids a second HTTP round trip.

<details>
<summary>View how both functions share the account handler</summary>

```python
def _account_call(body):
    request = func.HttpRequest(
        method="POST",
        url="http://localhost/api/accounts",
        headers={"Content-Type": "application/json"},
        body=json.dumps(body).encode("utf-8"),
    )
    result = handle_request(request)
    return result.status_code, parsed_body(result.get_body())
```

</details>

## Account operations

| Operation | Account system | ServiceNow | Response notifications |
| --- | --- | --- | --- |
| Lookup | Return the verified account record | None | None |
| Disable | Disable access | Submit a request when enabled | Send the outcome for automated response |
| Disable and reset | Invoke the combined disable and reset action | Submit a request when enabled | Send the outcome for automated response |
| Enable | Restore access | None | Suppressed |
| Simulate an approved disable | Leave the account unchanged | Create a test request | Send a simulation email |

**Simulation has external effects.** An approved simulation exercises ticket creation and email submission. A separate connectivity probe checks whether the account function responds without calling downstream services.

Both functions accept HTTP POST requests. The account handler reads the operation from the JSON body and checks update actions against an explicit list.

<details>
<summary>View account lookup and update validation</summary>

```python
VALID_ACTIONS = {"Disable", "DisableReset", "Enable"}

method = body.get("method")
if not isinstance(method, str) or method.upper() not in {"GET", "PATCH"}:
    raise ValueError("Supported methods are GET and PATCH.")

method = method.upper()
action = body.get("action")
if method == "PATCH" and (
    not isinstance(action, str) or action not in VALID_ACTIONS
):
    raise ValueError("Invalid account action.")
```

</details>

## Automated response workflow

1. **Screen the detection.** When a request includes detection details, the function checks them against configured criteria. It returns a skipped result for a nonmatch before contacting the identity systems.
2. **Resolve the account.** The account system returns a canonical username. The service queries Microsoft Graph and requires exactly one matching directory record.
3. **Evaluate policy.** The response function uses directory attributes and the applicable operating window to determine whether an automated change can proceed. A denied disable request can still notify responders that the account is at risk.
4. **Validate the notification.** For actions that require email, the function checks sender and recipient configuration and renders the message before requesting a change.
5. **Apply the change.** The shared handler repeats identity verification immediately before the update. For a disable action with ticketing enabled, it submits the ServiceNow request only after the account system confirms success.
6. **Report the outcome.** The response function submits applicable notifications through Microsoft Graph and returns the workflow result to the caller.

The response function checks the mail configuration and renders the message before requesting an update. This catches configuration and formatting errors before the account changes.

<details>
<summary>View notification checks before an account change</summary>

```python
if send_notification:
    stage = "notification_configuration"
    recipient = _recipients(is_protected, method, body["emailTeams"])
    if not os.getenv("MAIL_SENDER", "").strip():
        return notify_error("Mail sender is missing", 503, stage)
    if not os.getenv("MAIL_CLIENT_ID", "").strip():
        return notify_error("Mail identity is missing", 503, stage)

    stage = "notification_validation"
    _mail_html(body, user, "Notification validation", outcome="Validation only")
```

</details>

## Security & Design FAQ

<table>
  <tr>
    <td width="60" align="center"><h2>01</h2></td>
    <td>
      <strong>How does the service prevent changes to the wrong account?</strong>
      <p>Before each update, the handler checks the canonical username from the account system against Microsoft Entra ID. It stops the operation unless exactly one directory record matches.</p>
<details>
<summary>View implementation</summary>

```python
users = value.get("value") if isinstance(value, dict) else None
if (not isinstance(users, list) or len(users) != 1
        or value.get("@odata.nextLink")
        or value.get("@odata.count", 1) != 1):
    return 400, None, "Expected exactly one directory account."

validate_identity(original_input, username, users[0])
```

</details>
    </td>
  </tr>
  <tr>
    <td width="60" align="center"><h2>02</h2></td>
    <td>
      <strong>Why can a request return HTTP 200 without changing an account?</strong>
      <p>The response function can successfully evaluate a detection and still skip or deny the action. Callers check the response body to determine whether the account changed.</p>
<details>
<summary>View implementation</summary>

```python
# Policy denied the change, but Graph accepted the risk notification.
return _respond(
    {
        **decision,
        "success": False,
        "accountChanges": False,
        "serviceNowTicketsCreated": False,
        "emailAccepted": True,
    },
    200,
    code="partial",
    message="Account not disabled",
)
```

</details>
    </td>
  </tr>
  <tr>
    <td width="60" align="center"><h2>03</h2></td>
    <td>
      <strong>What happens if an account is disabled but ticket creation fails?</strong>
      <p>The account remains disabled. The service reports partial success so responders can check ServiceNow for an existing ticket before resubmitting the request.</p>
<details>
<summary>View implementation</summary>

```python
# The account system has already confirmed the update.
stage = "servicenow_order"
sn_status, sn_raw, sn_type = create_order(username, body, sn_target, sn_password)
if not 200 <= sn_status < 300:
    return failure(
        "Account update succeeded, but ServiceNow order failed",
        502, stage, partial_success=True, upstream_status=sn_status,
    )
```

</details>
    </td>
  </tr>
  <tr>
    <td width="60" align="center"><h2>04</h2></td>
    <td>
      <strong>What does a simulation test?</strong>
      <p>A simulation verifies the account and evaluates the response policy. If the policy allows the action, the service creates a ServiceNow test request and submits a simulation email without changing the account.</p>
<details>
<summary>View implementation</summary>

```python
# Require a distinct test endpoint before submitting a simulation ticket.
if body.get("serviceNowTarget") != "test":
    raise ValueError("Simulation requires a test target")

url = SERVICENOW_URLS["test"]
if not url or url == SERVICENOW_URLS.get("production"):
    raise RuntimeError("ServiceNow test endpoint is missing or equals production")
```

</details>
    </td>
  </tr>
  <tr>
    <td width="60" align="center"><h2>05</h2></td>
    <td>
      <strong>How does the application manage credentials?</strong>
      <p>The service retrieves integration credentials from Azure Key Vault at runtime. A dedicated managed identity handles email submission through Microsoft Graph.</p>
<details>
<summary>View implementation</summary>

```python
# Key Vault client
client = SecretClient(
    vault_url=f"https://{vault_name}.vault.azure.net/",
    credential=DefaultAzureCredential(),
)

# Dedicated identity for Microsoft Graph mail
mail_credential = ManagedIdentityCredential(client_id=mail_client_id)
```

</details>
    </td>
  </tr>
  <tr>
    <td width="60" align="center"><h2>06</h2></td>
    <td>
      <strong>How can responders trace a failed operation?</strong>
      <p>Responders use the <code>diagnosticId</code> in the error response to find the matching log entry. The <code>stage</code> and <code>codeVersion</code> fields identify the failed step and the deployed build.</p>
<details>
<summary>View implementation</summary>

```python
diagnostic_id = uuid.uuid4().hex
data = {
    "success": False,
    "error": message,
    "stage": stage,
    "diagnosticId": diagnostic_id,
    "codeVersion": code_version(),
    "partialSuccess": partial_success,
}
if upstream_status is not None:
    data["upstreamStatus"] = upstream_status

log_event(logging.ERROR, "request_failed", diagnosticId=diagnostic_id,
          stage=stage, status=status, partialSuccess=partial_success)
return json_response(data, status)
```

</details>
    </td>
  </tr>
</table>

## Automated testing

The Python test suite uses simulated service responses to exercise integration failures without modifying live accounts or creating tickets. Azure Pipelines disables network sockets during the test run.

| Test area | Behaviors covered |
| --- | --- |
| HTTP interface | Function registration, authentication level, malformed requests, and connectivity probes |
| Account changes | Supported actions, failed preflight checks, and ordering of account updates and ticket requests |
| Ticketing | Target selection and omission of both credential retrieval and API calls when ticketing is disabled |
| Notifications | Simulation and live message consistency, failure routing, and email suppression during account restoration |

The test checks both the returned status and the outbound calls. The lookup must be the only request, ruling out an account update or a ticket submission.

<details>
<summary>View unit test for a failed account lookup</summary>

```python
def test_failed_preflight_stops_patch_and_ticket(self):
    self.http.return_value = (404, b"missing", "text/plain")
    result = manager.user_account_manager(request({
        "username": "fixture",
        "method": "PATCH",
        "action": "Disable",
    }))

    self.assertEqual(result.status_code, 404)
    self.assertEqual([call.args[0] for call in self.http.call_args_list], ["GET"])
```

</details>

## Continuous integration and deployment

Azure Pipelines runs the test suite on changes to `main`. It publishes test results and coverage even when tests fail. Deployment requires a successful run on `main`.

The test environment writes JUnit and coverage reports to a temporary directory. Missing test results or empty coverage cause the reporting tasks to fail.

<details>
<summary>View the test and coverage pipeline</summary>

```yaml
- script: |
    set -euo pipefail
    mkdir -p "$REPORTS"
    "$(Agent.TempDirectory)/test-venv/bin/python" -m pytest tests/ \
      --disable-socket -p no:cacheprovider \
      --junitxml="$REPORTS/test-results.xml" \
      --cov=. --cov-report=xml:"$REPORTS/coverage.xml" \
      --cov-report=term-missing
  displayName: Run unit tests
  env:
    REPORTS: $(Agent.TempDirectory)/test-results
    COVERAGE_FILE: $(Agent.TempDirectory)/test-results/.coverage

- task: PublishTestResults@2
  condition: succeededOrFailed()
  inputs:
    testResultsFormat: JUnit
    testResultsFiles: $(Agent.TempDirectory)/test-results/test-results.xml
    failTaskOnFailedTests: true
    failTaskOnMissingResultsFile: true

- task: PublishCodeCoverageResults@2
  condition: succeededOrFailed()
  inputs:
    summaryFileLocation: $(Agent.TempDirectory)/test-results/coverage.xml
    failIfCoverageEmpty: true
```

</details>

The pipeline packages tracked files from the checked-out commit and requests a remote build in Azure. Deployment targets appear as pipeline variables in this excerpt.

<details>
<summary>View Function App packaging and deployment</summary>

```yaml
- script: |
    git archive --format=zip \
      --output="$(Build.ArtifactStagingDirectory)/function.zip" HEAD
  displayName: Package Function App

- task: AzureCLI@2
  displayName: Deploy Function App
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  inputs:
    azureSubscription: $(serviceConnection)
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az functionapp deployment source config-zip \
        --resource-group "$(resourceGroup)" \
        --name "$(functionAppName)" \
        --src "$(Build.ArtifactStagingDirectory)/function.zip" \
        --build-remote true
```

</details>

## Repository structure

```text
function_app.py       Registers the HTTP functions
functions/            Account operations and automated response workflows
services/             Account system, directory, ticketing, and email integrations
shared/               Identity validation, telemetry, and error responses
configuration.py      Application configuration loader
scripts/              Local validation and build version utilities
tests/                Automated workflow and integration boundary tests
azure-pipelines.yml   Test reporting, packaging, and deployment
```
