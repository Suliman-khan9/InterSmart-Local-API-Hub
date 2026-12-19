# InterSmart Local API Hub

**Windows desktop AI workflow hub | Local API | Browser profiles | n8n automation**

## [Download InterSmart 11.3.8.0 — Release Package (0.1 MB)](https://github.com/Suliman-khan9/InterSmart-Local-API-Hub/releases/download/r11-public-preview-11.3.8.0/InterSmart-Local-API-Hub-11.3.8.0-staging.zip)

**Current download: 11.3.8.0 Public Preview (pre-release).** New users need only the Setup.exe above. Full real-world customer testing is pending.

[Release details and checksums](https://github.com/Suliman-khan9/InterSmart-Local-API-Hub/releases/tag/r11-public-preview-11.3.8.0)

## What InterSmart does

InterSmart is a Windows desktop dashboard and local API for AI image and video workflows. It is designed to manage AI accounts, browser profiles, local API keys, job status and outputs in one place, with integration through the local API for automation tools such as n8n.

- **AI Accounts:** connect your own supported ChatGPT and Google Gemini accounts using the available sign-in options.
- **API Manager:** manage local access keys for compatible automation workflows.
- **Browser Pool:** add and manage separate browser profiles for your workflows; sign in manually using your own accounts.
- **Workflow automation:** connect compatible n8n workflows to the local API.
- **Updates:** signed Preview update packages use integrity verification and rollback safeguards.

Provider access, credits, quotas and eligibility depend on your own accounts and the provider's rules. The free Preview installer does not include paid provider credits or access. Provider distribution and third-party redistribution review remain pending.

## Windows installation

### Requirements

- 64-bit Windows, with a supported Chrome or Brave browser.
- Internet access for provider sign-in and workflows.
- Free disk space on the Windows system drive; allow at least 4 GB for installation and temporary files, and additional space for generated media.
- Your own provider accounts and any required project configuration.

### Install and open

1. Download **InterSmart-Local-API-Hub-Setup.exe** using the link at the top of this page.
2. Double-click the downloaded installer and follow the on-screen prompts.
3. The installer may offer to install a supported browser if one is not detected.
4. Launch InterSmart using its Preview shortcut.
5. In **AI Accounts**, use the available Connect option. Sign in through the provider's own browser page and review the requested permissions. Gemini may require your own Google OAuth Desktop client configuration JSON.
6. In **Browser Pool**, add the browser profiles you need and sign in manually. Never share your browser session, API keys or OAuth credentials.
7. Use **API Manager** to create the local keys you need for compatible workflows. Keep the keys private and use the local API details shown in the app.

**Windows security notice:** The Preview installer is not Authenticode-signed, so Windows SmartScreen may display an unknown-publisher warning. Download only from this repository and check the SHA-256 value against the release manifest. If Windows or antivirus flags the file, stop and investigate; do not disable security protection.

No separate PowerShell installation command or manual runtime setup is intended for normal customers.

## Existing users and updates

The current manual Update.exe targets the supported earlier Preview baseline 11.3.0.0. Do not apply it to unrelated installations or versions. Back up your data, close the Preview application and follow the updater instructions. If the updater rejects the baseline, stop and report the error rather than forcing it. In-app signed update verification passed in a local fixture; actual online UI apply and real customer migration remain unverified.

## Release assets explained

| File | Purpose |
| --- | --- |
| InterSmart-Local-API-Hub-Setup.exe | Complete new installation |
| Update.exe | Compatible existing Preview update |
| components.zip | Changed update components |
| channel.json and release.json | Version and update metadata |
| .sig files | Detached digital signatures |
| SHA256.txt | SHA-256 integrity checksums |
| Source code ZIP / TAR | GitHub-generated repository archive; not the Windows installer |

New customers do not need to download the other assets manually.

## Preview status and support

The Windows build's isolated assembly, signed local update feed, transactional apply, interrupted-update recovery and rollback fixtures passed. Clean customer installation, provider onboarding, real migration and live in-app update still require testing. Public Preview is not a stable production release.

If you encounter an issue, share the Windows version, InterSmart version, affected feature and exact error with the maintainer. Remove personal information, account credentials, API keys, OAuth tokens and browser data from screenshots or logs.

## Previous release

[Archived R11 Preview](https://github.com/Suliman-khan9/InterSmart-Local-API-Hub/releases/tag/r11-customer-preview) — retained for compatibility; **new users should download 11.3.8.0 using the top link.**

This repository is for customer downloads and documentation. It does not contain the private Admin repository or personal credentials.
