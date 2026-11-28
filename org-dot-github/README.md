# Applied Engineering Lab — Organization Setup Files

This repository contains shared GitHub community-health files and the organization profile README.

## Files

- `profile/README.md` — Organization overview shown on the GitHub organization profile (requires this `.github` repository to be public).
- `CONTRIBUTING.md` — Contribution workflow and standards.
- `CODE_OF_CONDUCT.md` — Collaboration expectations.
- `SECURITY.md` — Vulnerability reporting guidance.
- `PULL_REQUEST_TEMPLATE.md` — Default PR template.
- `ISSUE_TEMPLATE/` — Bug and feature request forms.

## Setup

1. Create a repository named `.github` under the Applied Engineering Lab organization.
2. To display the organization profile README, make this repository **public** and place `profile/README.md` in the default branch.
3. Add the other files to the repository's root and folders exactly as shown.
4. For private project repositories, copy community-health files/templates into each private repository if you need them available there. GitHub's organization-wide default community files are primarily fallback files for public repositories.
5. Review and replace the security-reporting contact guidance with a private contact method agreed by maintainers.
6. Create a separate project repository and add its project-specific workflow under `.github/workflows/`.

## Note on visibility

Your application repositories can remain private. The `.github` repository must be public for the organization profile README to be displayed publicly. If you want every repository to remain private, you can keep this repository private too, but the profile README will not be shown publicly.
