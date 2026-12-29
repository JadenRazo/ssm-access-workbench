<div align="center">

![SSM Access Workbench: familiar SSH, a scoped AWS access path](https://cdn.jsdelivr.net/gh/JadenRazo/ssm-access-workbench@c89d679b228c0a3cbd4f2d250ee81c3c9ae77c08/docs/assets/banner.svg)

# SSM Access Workbench

[![Verify](https://github.com/JadenRazo/ssm-access-workbench/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/JadenRazo/ssm-access-workbench/actions/workflows/verify.yml)

**Keep MobaXterm. Put AWS identity in front of the connection.**

PowerShell tools and an AWS console guide for Windows operators who need SSH and SFTP access to a Linux EC2 instance through IAM Identity Center and Session Manager.

[Start the lab](docs/aws-console-setup.md) · [Set up Windows](docs/windows-setup.md) · [Understand the design](docs/architecture.md) · [Read the case study](docs/case-study.md)

</div>

[![Access path. On a Windows workstation the launcher signs in through IAM Identity Center and starts the Session Manager plugin. MobaXterm connects to the plugin on 127.0.0.1 port 2222. The plugin and the SSM agent on the Linux EC2 instance each open an outbound connection to Session Manager. The agent reaches sshd on port 22 inside the instance. Direct SSH from outside is closed in the target design.](https://cdn.jsdelivr.net/gh/JadenRazo/ssm-access-workbench@c89d679b228c0a3cbd4f2d250ee81c3c9ae77c08/docs/diagrams/access-path.png)](docs/diagrams/access-path.svg)

> **Status: a reference implementation tried in one lab, not a finished production rollout.** On 11 September 2026 the
> scoped tunnel connected and the operator reported a working MobaXterm connection. The old direct SSH rule, limited to
> one source IP, still worked, and its removal was not verified. SFTP was not tested separately.
> [Verification ledger](docs/verification.md)

## At a glance

- **No inbound port in the target design.** The workstation and the instance both connect outward to AWS. Closing port 22
  is a separate last step, after a recovery test.
- **One instance, one document.** The role may start one custom Session document on one instance, and that document fixes
  the destination to port 22 ([policy](examples/permission-set.json), [document](examples/session-document.json)).
- **Wrong account or role: no tunnel.** The launcher checks both before it asks AWS for a session
  ([Workbench.psm1](scripts/Workbench.psm1)).
- **SSH still does its own job.** sshd checks a key and a Linux account. AWS access alone does not open a shell.
- **Tests need no AWS account.** They run on Windows and Ubuntu for every change ([test scope](docs/verification.md#automated-checks)).

## The problem

A Windows operator needs MobaXterm's terminal and file browser. The team wants AWS sign-in to be required before the
connection can open. An SSH key and a source-IP rule already give authentication and network filtering, but they work
independently of the operator's AWS access.

An SSM tunnel makes AWS authorization part of the route, once the other routes are closed. Creating the tunnel does not
remove the old route by itself.

## How the connection works

| Part | What it does |
| :--- | :--- |
| Launcher (`Start-Workbench.ps1`) | Checks settings, tools, profile, local port and identity, then starts the session |
| IAM Identity Center | Browser sign-in with the organization's MFA policy. Issues temporary AWS access |
| Permission set | Allows one instance and one administrator-owned Session document |
| Session Manager | Joins the two outbound connections and carries the encrypted SSH traffic |
| Session Manager plugin | Listens on `127.0.0.1:2222` on the workstation |
| SSM agent and sshd | The agent connects to port 22 inside the instance. sshd checks the key and the Linux account |

1. **Identify the operator.** Identity Center issues temporary AWS access after the sign-in policy is satisfied.
2. **Authorize the route.** IAM checks the instance and the document.
3. **Authenticate on Linux.** MobaXterm connects to the local port and signs in with its SSH key.

The launcher's checks prevent mistakes. They are not a security boundary, because an operator can edit the script. The
controls that hold are IAM, the network and sshd. [Trust boundaries and limits](docs/security-model.md)

## Set up once, connect every day

[![Three lanes. An administrator generates a policy and a session document, reviews them, creates them in AWS and closes port 22 after a recovery test. An operator checks tools, signs in, verifies the role and saves settings. For every connection the launcher checks settings and tools, the AWS profile, the local port and the identity before the tunnel opens.](https://cdn.jsdelivr.net/gh/JadenRazo/ssm-access-workbench@c89d679b228c0a3cbd4f2d250ee81c3c9ae77c08/docs/diagrams/setup-and-connect.png)](docs/diagrams/setup-and-connect.svg)

| Tool | Purpose | Changes |
| :--- | :--- | :--- |
| [`New-AccessPackage.ps1`](scripts/New-AccessPackage.ps1) | Collect deployment values; generate IAM policy and Session document JSON | New local files only |
| [`Initialize-Workbench.ps1`](scripts/Initialize-Workbench.ps1) | Run the AWS SSO wizard, verify the account and role, save workstation settings | New AWS CLI profile when requested; local configuration |
| [`Start-Workbench.ps1`](scripts/Start-Workbench.ps1) | Reuse valid credentials or offer browser sign-in, verify identity, open the tunnel | SSO cache as needed; an SSM session |
| [`Test-Workbench.ps1`](scripts/Test-Workbench.ps1) | Check tools, SSO profile, caller identity, and local port | Read-only; no automatic login |
| [`New-WorkbenchShortcut.ps1`](scripts/New-WorkbenchShortcut.ps1) | Create a desktop launcher for this checkout | A Windows `.lnk` file |

The scripts ask for identifiers, never passwords, MFA codes, access keys, or private key contents. Existing toolkit
configuration files and shortcuts are not overwritten; AWS CLI manages its own profile and SSO-session settings. AWS
resources are created by hand in the console, so each permission and dependency stays visible.

## Get started

**Supported workstation:** Windows with PowerShell **7.4+**, AWS CLI **v2**, the AWS Session Manager plugin, and MobaXterm. The reference target is Linux EC2 in the commercial `aws` partition. See the [installation and script-trust instructions](docs/windows-setup.md#1-install-the-workstation-tools).

Download or clone this repository into a permanent folder, inspect the scripts, then open **PowerShell 7** in that folder.

**1. Administrator: prepare the access path**

```powershell
pwsh -NoProfile -File .\scripts\New-AccessPackage.ps1
```

Follow the [AWS console guide](docs/aws-console-setup.md) to create the Session document, permission set, group assignment, and instance prerequisites. The generated JSON is for review; nothing is applied automatically.

**2. Operator: configure the workstation**

```powershell
pwsh -NoProfile -File .\scripts\Initialize-Workbench.ps1
```

Save a MobaXterm session for `127.0.0.1`, port `2222` (or your agreed document port), your **Linux** username, and your protected SSH key. Verify the host fingerprint before accepting it. The [Windows guide](docs/windows-setup.md#3-save-the-mobaxterm-session) walks through the clicks.

**3. Every day**

Double-click **SSM Access Workbench**, complete browser sign-in if needed, wait for the port-open message, and open the saved MobaXterm session. Keep the tunnel window open while working.

## Where this pattern fits

It fits authorized operators who need their existing SSH and SFTP tools, and a team that wants to manage the access path
through Identity Center. Administrators must grant both the AWS permissions and the Linux access; installing the toolkit
grants neither.

**It is not a universal enterprise standard.** IP-restricted SSH with protected keys can also be a defensible design. This
pattern adds central AWS authorization and makes it possible to remove inbound SSH. In return it keeps host credentials and
depends on AWS sign-in, Session Manager and its agent. It does not keep the old source-IP restriction by itself.
[Compare the controls](docs/security-model.md#compared-with-ip-restricted-ssh) · [Review the alternatives](docs/decisions/001-access-pattern.md)

| Decision | What it achieves | What it does not establish |
| :--- | :--- | :--- |
| Identity Center with MFA | Centralized sign-in and temporary AWS credentials | A new MFA challenge for every SSH connection |
| One instance + one custom document | Restricts this role's Session Manager entry point | Restricts everything an authenticated shell can do |
| Close inbound SSH after verification | Removes the direct route that relies on network rules and SSH authentication | Makes an exposed private key harmless on every network |
| Separate Linux authentication | Preserves SSH/SFTP and an OS authorization boundary | Automatically maps the SSO user to an individual Linux account |
| Session lifecycle audit | Records AWS control-plane activity | Records SSH commands or SFTP file contents |
| Account and role checks in the launcher | Catches wrong-profile and administrator-role mistakes | A security boundary against a user who can edit the script |

A native SSM shell or a certificate-based access platform may fit better when you must avoid long-lived SSH keys, record
commands, or issue short-lived host credentials. [Decision record](docs/decisions/001-access-pattern.md)

## Evidence

| What | Result | Limit |
| :--- | :--- | :--- |
| Scoped tunnel, 11 September 2026 | Session Manager showed a connected session owned by the expected role | Does not prove that direct SSH was closed |
| MobaXterm, same lab | The operator reported a successful connection | No independent MobaXterm or SFTP test |
| IAM policy | Access Analyzer returned no findings. Simulation allowed the intended target and denied others | Not the same as real denied API calls |
| Automated tests, commit `8e1484c` | 47 passed on Windows Server 2025, 46 on Ubuntu 24.04 | AWS calls are replaced by test doubles |

The [verification ledger](docs/verification.md) has the full record and the 17 manual checks a deployment still needs.

## Problems solved

| Problem | Cause | What changed |
| :--- | :--- | :--- |
| A correct-looking profile pointed to an administrator role in another AWS account | A profile name proves nothing about the account behind it | The launcher checks the profile, the account and the pinned role before every session |
| An IAM user was refused although the MFA device was valid | The policy was attached as a permissions boundary, which limits access but grants none | The [IAM guide](docs/iam-policy.md) says what a boundary does and does not grant |
| The documentation check failed on Windows only | Text was decoded with the system language setting | Files are read as UTF-8 explicitly |

The first two are told in the [case study](docs/case-study.md), the third in the [verification ledger](docs/verification.md#repository-review-record).

## Run the checks

```powershell
pwsh -NoProfile -File .\tests\Run-Tests.ps1
python .\tests\check_repository.py
```

No AWS account or test framework installation is required. GitHub Actions runs the same checks on Windows and Linux.

## Documentation

| If you want to… | Read |
| :--- | :--- |
| Reproduce the infrastructure through the console | [AWS setup](docs/aws-console-setup.md) |
| Onboard a Windows user and create shortcuts | [Windows setup](docs/windows-setup.md) |
| Understand the architecture and alternatives | [Architecture](docs/architecture.md) · [Decision record](docs/decisions/001-access-pattern.md) |
| Inspect least privilege and its limits | [IAM policy](docs/iam-policy.md) · [Security model](docs/security-model.md) |
| Diagnose a failed connection | [Troubleshooting](docs/troubleshooting.md) |
| Remove access or recover safely | [Operations runbook](docs/operations.md) |
| Understand what happened and practice explaining it | [Case study](docs/case-study.md) · [Interview preparation](docs/interview-prep.md) |
| Contribute or verify a change | [Contributing](CONTRIBUTING.md) · [Verification](docs/verification.md) |

AWS's own description of this connection type: [SSH connections through Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html).

The pictures in `docs/diagrams/` are SVG files that can be edited. Each PNG is made from its SVG at twice the size.

Built by [Jaden Razo](https://github.com/JadenRazo). Code and original documentation are [MIT licensed](LICENSE). AWS and MobaXterm are third-party products; this project is independent and is not an AWS or Mobatek certification.
