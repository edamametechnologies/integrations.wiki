## Overview

This guide will walk you through the steps to configure Azure for use with our access control system, specifically focusing on setting up IP whitelists and implementing Azure AD Conditional Access policies.

## Prerequisites

Before starting, ensure that you meet the following requirements:

- **Azure Subscription**: You need an active Azure subscription to create and manage resources.
- **Admin Access**: You must have administrative privileges within the Azure account.
- **Azure AD Premium P2**: Ensure that you have Azure AD Premium P2 or Enterprise Mobility + Security E5 for Conditional Access policies.

## Step 1: Create an Azure Active Directory Application

To enable our system to communicate with the Azure APIs, you need to register an application in Azure Active Directory.

1. Log in to the [Azure Portal](https://portal.azure.com).
2. In the search bar, select **Microsoft Entra ID**.
![Screenshot 2024-08-13 at 4 58 16 PM](https://github.com/user-attachments/assets/508e3b4a-39cd-41c5-aed7-47de4beab164)

3. Click on the button **Add** and **App registrations**.
![Screenshot 2024-08-13 at 4 59 17 PM](https://github.com/user-attachments/assets/d9c3329e-df67-4e46-8f2e-684270eed4ee)

5. Provide a name for your application (e.g., “EDAMAME Security IP CAC”) and select the supported account types.
![Screenshot 2024-08-13 at 4 59 44 PM](https://github.com/user-attachments/assets/c77998e5-2437-4df3-ac63-0c151b599755)

6. Under **Redirect URI (optional)**, you can leave it blank or set it as needed for your application.
7. Click **Register**.

## Step 2: Set Up Application Permissions

To enable the necessary access, configure the following permissions:

1. In your newly registered application, go to **Manage** and **API Permissions** in the left sidebar.
2. Click **Add a permission**.
3. Select **Microsoft Graph** and then choose **Application permissions**.
4. Add the following permissions:
    - **Policy.Read.All**
    - **Policy.ReadWrite.ConditionalAccess**
5. Click **Add permissions**.
6. Click **Grant admin consent for [your organization]** to apply the permissions.

## Step 3: Generate a Client Secret

1. In your newly registered application, go to **Certificates & secrets** in the left sidebar.
2. Click on **New client secret**.
3. Add a description and choose the expiration period for the secret.
4. Click **Add**.
5. Copy the generated secret value immediately and keep it secure, as it will not be displayed again.

## Step 4: Retrieve Your Azure Subscription ID and Tenant ID

You'll need to know your Azure Subscription ID and Tenant ID to complete the integration.

1. Go to **Azure Active Directory** in the left sidebar.
2. Under **Manage**, select **Properties**.
3. Note down your **Tenant ID**.
4. Navigate to **Subscriptions** in the left sidebar.
5. Select your subscription and note down the **Subscription ID**.

## Step 5: Create a Trusted Named Location

Create a trusted named location to be used in your conditional access policy.

1. Go to **Azure Active Directory** in the left sidebar.
2. Select **Security** > **Conditional Access** > **Named locations**.
3. Click **New location**.
4. Provide a name for the location (e.g., “EDAMAME Security IP CAC - Trusted”).
5. Add a dummy IP address (e.g., `192.168.1.1/32`).
6. Click **Create**.

## Step 6: Disable Security Defaults

If Security Defaults are enabled, you need to disable them to set up Conditional Access policies.

1. Go to **Azure Active Directory** in the left sidebar.
2. Select **Properties** under **Manage**.
3. Click **Manage Security Defaults** at the bottom of the page.
4. Set **Enable Security Defaults** to **No**.
5. Click **Save**.

## Step 7: Create a Conditional Access Policy

Now, create a Conditional Access policy to control access based on the trusted IP location.

1. Go to **Azure Active Directory** in the left sidebar.
2. Select **Security** > **Conditional Access**.
3. Click **New policy**.
4. Provide a name for the policy.
5. Under **Assignments**:
    - **Users and groups**: Select the user(s) or group(s) this policy will apply to (e.g., jdoe@acme.cpm).
    - **Cloud apps or actions**: Select **Select apps** and choose the specific apps (e.g., Microsoft Teams).
    - **Conditions**: Set **Locations** to include the trusted location you created earlier.
6. Under **Access controls**:
    - **Grant**: Select **Grant access**
7. Click **Create** to save the policy.

## Step 8: Configure the Integration in EDAMAME Hub

1. Visit the [EDAMAME Hub](https://hub.edamame.tech).
2. Select your domain.
3. Navigate to the **Access Control** section.
4. Click on the **Integrations** tab.
5. Locate the Azure integration and click **Set Up**.
6. Enter the **Client ID**, **Client Secret**, **Subscription ID**, and **Tenant ID** obtained in previous steps.
7. Click **Create Integration**.
8. If the credentials are correct, the integration will be successfully established.

## Final Step: Create Conditional Access Rules in EDAMAME Hub

With the integration now set up, you can proceed to create conditional access rules to secure your environment.

## Notes
Microsoft endpoints are now in IPv6, this means that if the device running the EDAMAME app or CLI is behind an IPv6 router, the access control will drive access for each devices individually even if the router is configured with IPv4 NAT.