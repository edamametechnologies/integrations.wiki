## Overview

This guide will walk you through the steps to configure GitHub for use with our access control system.

## Prerequisites

Before starting, ensure that you meet the following requirements:

- **GitHub Enterprise Account**: IP allow lists are available only for organizations using GitHub Enterprise Cloud.
- **Admin Access**: You must have administrative privileges in the GitHub Enterprise account.

## Step 1: Create a Personal Access Token

To enable our system to communicate with the GitHub GraphQL API, you need to generate a personal access token.

1. Log in to [GitHub](https://github.com).
2. In the upper-right corner, click your profile photo, and select **Settings**.
3. In the left sidebar, click **Developer settings**.
4. In the **Personal access tokens** section, select **Tokens (classic)**.
5. Click **Generate new token**, then select **Generate new token (classic)**.
6. For the token’s scope, choose **admin:org**.
7. Set an expiration period for the token (recommended: 60 days). Ensure you renew the token before it expires.
8. Click **Generate token**.
9. Copy the generated token and keep it secure for use in the next steps.

## Step 2: Retrieve Your GitHub Enterprise Organization Name

You'll need to know the name of your GitHub Enterprise organization to complete the integration.

1. Log in to [GitHub](https://github.com).
2. In the upper-right corner, click your profile photo, then select **Your organizations**.
3. A list of organizations you belong to will appear. Note down the name of the organization you intend to integrate.

## Step 3: Configure the Integration in Edamame Dashboard

1. Visit the [Edamame Dashboard](https://hub.edamame.tech).
2. Select your domain.
3. Navigate to the **Access Control** section.
4. Click on the **Integrations** tab.
5. Locate the GitHub integration and click **Set Up**.
6. Enter the personal access token generated in Step 1 and the organization name retrieved in Step 2.
7. Click **Create Integration**.
8. If the token and organization name are correct, the integration will be successfully established.

## Step 4: Activate the IP Allow List
To enhance security, you need to activate the IP allow list for your GitHub organization.

1. Go to the Settings of your organization on GitHub.
2. Navigate to the Authentication security section.
3. In the IP allow list section, enter the IP address of our proxy: 52.30.191.172. This IP will be used to add or remove IPs as needed.
4. For additional security, we recommend adding your IP address as well. This ensures you maintain access to your repository in case of any issues.
5. Click the Enable IP allow list button to activate the allow list.

## Final Step: Create Conditional Access Rules

With the GitHub integration now set up, you can proceed to create conditional access rules to secure your environment.