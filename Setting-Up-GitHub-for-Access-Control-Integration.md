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
<img width="1121" alt="Screenshot 2024-08-13 at 2 19 34 PM" src="https://github.com/user-attachments/assets/d9342373-bcbd-4c0e-9a9d-07a8122d3e32">

3. In the left sidebar, click **Developer settings**.
<img width="1121" alt="Screenshot 2024-08-13 at 2 19 57 PM" src="https://github.com/user-attachments/assets/4d75dbe3-d5dd-4733-bfa8-948f4b0d0047">

4. In the **Personal access tokens** section, select **Tokens (classic)**.
5. Click **Generate new token**, then select **Generate new token (classic)**.
<img width="1120" alt="Screenshot 2024-08-13 at 2 21 46 PM" src="https://github.com/user-attachments/assets/4da15de5-ba51-43fc-a5bb-4a63531d1f81">

6. For the token’s scope, choose **admin:org**.
<img width="1119" alt="Screenshot 2024-08-13 at 2 22 24 PM" src="https://github.com/user-attachments/assets/afcb3de1-22db-499b-9161-2000169f4cb9">

7. Set an expiration period for the token (recommended: 60 days). Ensure you renew the token before it expires.
8. Click **Generate token**.
9. Copy the generated token and keep it secure for use in the next steps.

## Step 2: Retrieve Your GitHub Enterprise Organization Name

You'll need to know the name of your GitHub Enterprise organization to complete the integration.

1. Log in to [GitHub](https://github.com).
2. In the upper-right corner, click your profile photo, then select **Your organizations**.
![image](https://github.com/user-attachments/assets/dfd6117e-173a-4886-9e46-0c6e5beb3518)

3. A list of organizations you belong to will appear. Note down the name of the organization you intend to integrate.
![Screenshot 2024-08-13 at 2 34 17 PM](https://github.com/user-attachments/assets/520f3997-c0c4-425b-9835-ae9f5a748bc3)

## Step 3: Configure the Integration in Edamame Dashboard

1. Visit the [Edamame Dashboard](https://hub.edamame.tech).
2. Select your domain.
3. Navigate to the **Access Control** section.
<img width="1122" alt="Screenshot 2024-08-13 at 2 23 06 PM" src="https://github.com/user-attachments/assets/b28e1be2-f378-4e65-87f3-4d277cf82e8a">

4. Click on the **Integrations** tab.
<img width="1120" alt="Screenshot 2024-08-13 at 2 23 32 PM" src="https://github.com/user-attachments/assets/7d6525e4-14a2-4969-b2e9-d2b44f5af301">

5. Locate the GitHub integration and click **Set Up**.
<img width="1122" alt="Screenshot 2024-08-13 at 2 23 50 PM" src="https://github.com/user-attachments/assets/9c39f5e6-0646-4072-be24-672d3d8a34c2">

6. Enter the personal access token generated in Step 1 and the organization name retrieved in Step 2.
7. Click **Create Integration**.
8. If the token and organization name are correct, the integration will be successfully established.
<img width="1120" alt="Screenshot 2024-08-13 at 2 24 33 PM" src="https://github.com/user-attachments/assets/a4a55076-6dc0-402e-9bc6-2ffddd3c1870">


## Step 4: Activate the IP Allow List
To enhance security, you need to activate the IP allow list for your GitHub organization.

1. Go to the Settings of your organization on GitHub.
<img width="1119" alt="Screenshot 2024-08-13 at 2 26 12 PM" src="https://github.com/user-attachments/assets/ef989a41-2357-40f4-ae4b-976421e00524">

2. Navigate to the Authentication security section.
<img width="1120" alt="Screenshot 2024-08-13 at 2 26 30 PM" src="https://github.com/user-attachments/assets/b51da212-3acc-4447-8e02-aee47b1abf3f">

3. In the IP allow list section, enter the IP address of our proxy: 52.30.191.172. This IP will be used to add or remove IPs as needed.
4. For additional security, we recommend adding your IP address as well. This ensures you maintain access to your repository in case of any issues.
5. Click the Enable IP allow list button to activate the allow list.
<img width="1123" alt="Screenshot 2024-08-13 at 2 27 15 PM" src="https://github.com/user-attachments/assets/c848fada-9d2a-418f-aab8-bb25c6f6b96a">


## Final Step: Create Conditional Access Rules

With the GitHub integration now set up, you can proceed to create conditional access rules to secure your environment.