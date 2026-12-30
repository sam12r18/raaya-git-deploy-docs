# Raaya Git Deploy

**Review the changes. Verify the build. Deploy what you approve.**

[فارسی](README.fa.md) · [Workflow guide](docs/WORKFLOW.md) · [Roadmap](docs/ROADMAP.md)

Raaya Git Deploy is a developer workbench for reviewing Git changes, validating an application, and transferring selected files to a web host or server. It is designed for modern development workflows, including changes made by AI coding assistants, without taking deployment decisions away from the developer.

## What the workbench does

1. Open a Git repository and inspect its branch, commits, and changed files.
2. Review file differences and compare with the deployment target where supported.
3. Run your build and test commands in your local development environment.
4. Select only the files and build outputs you intend to deploy.
5. Review the destination mapping and transfer plan before confirming.
6. Monitor transfers and inspect their results and history.

## Platforms and availability

| Windows desktop | Android |
| --- | --- |
| Git review and file differences | Independent GitHub repository browsing |
| Integrated terminal and saved commands | Commit and changed-file review |
| Deployment planning, transfer queue and history | Mapped selected-file transfers and history in development |

Windows development builds include FTP, FTPS and SFTP integration; capabilities differ across platforms and versions. Android is in development and must pass production signing, device and real-host validation before general distribution.

The core Windows application is intended to remain **free to use**. Optional advanced desktop-to-mobile connectivity and synchronized workflows are being considered for the future; they are not current paid features.

Official product website: `gitdeploy.raayasun.ir` (planned). Verified release/download links will be listed here once ready for public distribution.

## Deployment safety

Review approval and deployment selection are distinct. Preview local-to-remote destination mapping, protect credentials and confirm sensitive operations. Test a new workflow on a non-production target first. No tool can guarantee a risk-free deployment.

This repository is for public product documentation, feedback and release information only. The application source code is maintained separately and is not included here. Free to use does not mean open-source licensed.

A product from **Raayasan**.
