---
title: AzPolicyLens v3.0.0 Update
date: 2026-12-24 12:00
author: Tao Yang
permalink: /2026/12/24/azpolicylens-v3-update
summary: Updates and new features in AzPolicyLens v3.0.0
categories:
  - Azure
tags:
  - Azure
  - Azure Policy
  - DevOps

---

## Introduction

I have just released version 3.0.0 of [AzPolicyLens](https://aka.ms/AzPolicyLens). If you are new to this solution, please read my [introduction post](/2026/05/03/azpolicylens) first.

This release includes:

- **Built-in policy version comparison**: The wiki now shows where older versions of built-in policy definitions and initiatives are in use, and what has changed in the latest version.
- **Token renewal during environment discovery**: The discovery can now renew the Azure access token during a long run, instead of failing when the token expires.
- **New and updated documentation**: This includes an upgrade guide, a rewritten guide for generating the wiki manually, and several new FAQs.
- **Bug fixes and security improvements**

## New Features

### Built-in Policy Version Comparison

Azure Policy supports [versioning for built-in definitions and initiatives](https://learn.microsoft.com/azure/governance/policy/concepts/assignment-structure#policy-definition-id-and-version). The `definitionVersion` property of an assignment, or of a member policy in an initiative, determines which version is used. For example, `1.*.*` always resolves to the latest `1.x.x` version, even if version `2.0.0` is available.

This makes it easy to fall behind without noticing. Previously, AzPolicyLens only documented the latest version of each built-in policy, which was not necessarily the version being used in your environment. If you rely heavily on built-in policy definitions and initiatives, I strongly recommend upgrading to v3 to take advantage of this new capability.

In v3, the environment discovery works out the effective version for each assignment and initiative member policy, and also captures the older versions that are in use. The wiki then presents this information in the following places.

#### Policy Assignment Pages

The assignment pages now show the version pattern configured in the assignment (e.g. `1.*.*`) for built-in definitions and initiatives.

![01](/assets/images/2026/12/azpolicylens-v3-01.jpg)

#### Policy Definition and Initiative Pages

The definition and initiative pages now show:

1. The latest version, and whether any older versions are in use

   ![02](/assets/images/2026/12/azpolicylens-v3-02.jpg)

2. The effective version for each related assignment

   ![03](/assets/images/2026/12/azpolicylens-v3-03.jpg)

3. The effective version of the definition in each related initiative (definition pages only)

   ![04](/assets/images/2026/12/azpolicylens-v3-04.jpg)

4. The full JSON definition of each older version in use

   ![05](/assets/images/2026/12/azpolicylens-v3-05.jpg)

5. The differences between each older version in use and the latest version (turned off by default for initiatives). Only the changed lines and a few surrounding lines are displayed. JSON properties that have only been moved are ignored, so you can focus on the actual changes.

   ![06](/assets/images/2026/12/azpolicylens-v3-06.jpg)

#### New Recommendations

Two new recommendations have been added to the Analysis page of the detailed wiki:

- **Old Built-in Initiative Versions in Use**

  ![07](/assets/images/2026/12/azpolicylens-v3-07.jpg)

- **Old Built-in Definition Versions in Use**

  ![08](/assets/images/2026/12/azpolicylens-v3-08.jpg)

They give you a list of the built-in policies to review and update.

:memo: Built-in initiatives can also reference older versions of built-in definitions. You cannot change these references because the built-in initiatives are maintained by Microsoft. In this case, check if a newer version of the initiative is available, or create a custom initiative that references the latest versions of the definitions.

### Other New Features

- Version comparison can be [configured for each wiki](https://github.com/Azure/AzPolicyLens/blob/main/docs/how-to/pipeline-configuration-file.md)
- [Token renewal during environment discovery](https://github.com/Azure/AzPolicyLens/blob/main/docs/faq.md#how-is-the-azure-oauth-token-handled-during-the-environment-discovery) for large environments. This is turned off by default in the pipelines. To turn it on, set `useStaticToken` to `false` for the environment in your pipeline configuration file.

## Documentation Updates

New:

- [Upgrade Guide](https://github.com/Azure/AzPolicyLens/blob/main/docs/how-to/upgrade-guide.md)
- [FAQ: How is the Azure oAuth token handled during the environment discovery?](https://github.com/Azure/AzPolicyLens/blob/main/docs/faq.md#how-is-the-azure-oauth-token-handled-during-the-environment-discovery)
- [FAQ: What recommendations are provided by the wiki, and how do I resolve them?](https://github.com/Azure/AzPolicyLens/blob/main/docs/faq.md#what-recommendations-are-provided-by-the-wiki-and-how-do-i-resolve-them)
- [FAQ: What are the limitations of GitHub wikis for large Azure environments?](https://github.com/Azure/AzPolicyLens/blob/main/docs/faq.md#what-are-the-limitations-of-github-wikis-for-large-azure-environments)
- [FAQ: Why is the content at the end of a large GitHub wiki page missing?](https://github.com/Azure/AzPolicyLens/blob/main/docs/faq.md#why-is-the-content-at-the-end-of-a-large-github-wiki-page-missing)

Updated:

- [How to Manually Generate Policy Wiki](https://github.com/Azure/AzPolicyLens/blob/main/docs/how-to/manually-generate-policy-wiki.md)
- [Azure DevOps Wiki Setup Guide](https://github.com/Azure/AzPolicyLens/blob/main/docs/how-to/ado-wiki-setup.md)
- [GitHub Wiki Setup Guide](https://github.com/Azure/AzPolicyLens/blob/main/docs/how-to/github-wiki-setup.md)
- [Pipeline Configuration File](https://github.com/Azure/AzPolicyLens/blob/main/docs/how-to/pipeline-configuration-file.md)

## Bug Fixes and Maintenance

- Environment discovery no longer fails when no additional built-in policy metadata is configured
- Policy definition JSON in the wiki now keeps empty values
- The Analysis page no longer reports a clean result for policy initiatives when undefined security controls are found
- GitHub Actions are pinned to full-length commit SHAs, and Dependabot now covers the composite actions

## How to Upgrade

Please follow the [Upgrade Guide](https://github.com/Azure/AzPolicyLens/blob/main/docs/how-to/upgrade-guide.md).

## Conclusion

Keeping track of built-in policy versions is difficult to do manually, especially when you have many assignments and initiatives.

**At the time of writing, I am not aware of any native way to compare policy versions in the Azure portal.** You can select and view each version of a definition or initiative, but the portal does not show you what has changed between them. Microsoft has [announced](https://techcommunity.microsoft.com/blog/azuregovernanceandmanagementblog/public-preview-annoucement-azure-policy-custom-policy-versioning/4556461) that it is working on a side-by-side version comparison. In the meantime, AzPolicyLens v3 fills this gap by showing you what is out of date and what will change before you update.

The full list of changes can be found in the [v3.0.0 release notes](https://github.com/Azure/AzPolicyLens/releases/tag/v3.0.0). If you have any feedback or feature requests, please [raise an issue](https://github.com/Azure/AzPolicyLens/issues) in the GitHub repository.
