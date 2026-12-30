# Security policy

This policy covers every repository of [escarcelle](https://github.com/escarcelle) that has no security policy of its own.

## Reporting a vulnerability

Report a vulnerability privately. Do not open a public issue, pull request or comment about it.

1. Open the affected repository on GitHub and select the **Security and quality** tab at the top.
2. Select **Report a vulnerability**. GitHub opens a private form. Only you, the maintainer and the people the maintainer adds to your report can read it. GitHub's guide to [reporting a vulnerability privately](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability) shows each step.
3. Describe the affected version or commit, the steps that reproduce the problem and what an attacker could do with it.

An archived repository has no **Report a vulnerability** button. If the repository you're reporting on has none, use the [form on escarcelle/.github](https://github.com/escarcelle/.github/security/advisories/new) and name the repository in your report.

Some repositories package another project's software, such as the program a container image runs. If the problem is in that software, please report it to that project as well.

## What happens after you report

You'll get a reply within 7 days. The fix is prepared in private and released before the vulnerability is made public, normally within 90 days of your report.

## Supported versions

The newest stable version gets security fixes, unless a repository's README or its own security policy names other versions. Fixes in dependencies are published for it as patch versions, such as `v1.2.1`. Older versions get none, so upgrade to the newest one. A repository that has no stable version yet gets fixes in its next test version, such as `v1.0.0-dev.8`.

## Verifying a release

Each container image is built on GitHub's machines by [escarcelle/ci](https://github.com/escarcelle/ci), and GitHub keeps a signed record of the commit it was built from. To check it, install the [GitHub CLI](https://cli.github.com/), sign in with `gh auth login` and run the command below. An image has the name of its repository, and a version looks like `v1.2.0`. The image is genuine if the command ends without an error.

```sh
gh attestation verify oci://ghcr.io/escarcelle/<repository>:<version> \
  --repo escarcelle/<repository> \
  --signer-workflow escarcelle/ci/.github/workflows/publish.yaml
```

Go modules are published as Git tags. By default the Go toolchain checks every module it downloads against the [Go checksum database](https://sum.golang.org). `go mod verify` compares the copies on your machine with what was downloaded. Go modules carry no separate signature.
