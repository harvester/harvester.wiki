This guidance applies to every released version that has not yet reached EoL/EoM. Whenever we discover a known issue affecting any such version, the steps below describe how to handle it.

The required action depends on the severity of the issue.

## Handling by severity

### severity/2 and below

Add the appropriate known-issue label to the issue. No further action is required. The release note already includes a Known Issues list that users can consult, and the labeled issue will be surfaced there.

### severity/1 and above

These issues require active communication and a remediation path:

* Announce the issue in the following Slack channel: _**#prod-ranchersupport-harvester**_, _**#discuss-suse-virtualization**_, and _**#harvester**_ channel in _**Rancher Users Slack**_
* Provide a clear workaround so affected users can mitigate the issue.
* If no workaround is available, escalate to a hotfix:
  * Create a HOTFIX issue to track the fix.
  * Release a hotfix image containing the fix.
  * Provide documentation explaining how users should apply (patch to) the hotfix image.
* Update the release note to record the issue and the hotfix.

## Hotfix timing and version coverage

Once we decide a hotfix is needed, we still have to decide which active versions receive the hotfix image, and when. This is a case-by-case judgment rather than a fixed rule:


* Driven by demand. Whether a specific version gets its own hotfix image depends on the actual request/need, especially for issues that have no workaround. If users on a given version need it, we ship it for that version.
* Skip if the next patch release is imminent. If we are already close to the next patch release for a branch, there is no need to produce a separate hotfix image for the current patch. Users can simply wait for the upcoming release. For example, if v1.8.2 is about to ship, we may skip a dedicated v1.8.1 hotfix.

## Example

[harvester/harvester#11129](https://github.com/harvester/harvester/issues/11129) - This one is classified as _severity/1_, and no workaround was available. It was therefore handled as follows:

* A HOTFIX issue was created: [harvester/harvester#11207](https://github.com/harvester/harvester/issues/11207).
* The hotfix image was released.
* The issue and its remediation were announced in the relevant Slack channel(s) and recorded in the release note.

## Quick reference

Severity | Label | Slack announcement | Workaround | Hotfix (issue + image + patch doc) | Release note
-- | -- | -- | -- | -- | --
severity/2 and below | Required | — | — | — | -
severity/1 and above (workaround exists) | Required | Required | Required | — | Required
severity/1 and above (no workaround) | Required | Required | — | Required | Required

