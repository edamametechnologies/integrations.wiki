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
![Screenshot 2024-08-13 at 5 23 58 PM](https://github.com/user-attachments/assets/791a5447-e4d9-4a5a-a84a-4dc5cd64a4b8)

2. Click **Add a permission**.
![Screenshot 2024-08-13 at 5 24 13 PM](https://github.com/user-attachments/assets/bf405fd6-c50c-4a90-b63b-6ff83fb180ef)

3. Select **Microsoft Graph** 
![Screenshot 2024-08-13 at 5 24 34 PM](https://github.com/user-attachments/assets/1e455208-94a9-4508-bdb4-f01b5051af60)

4. Then choose **Application permissions**.
![Screenshot 2024-08-13 at 5 25 09 PM](https://github.com/user-attachments/assets/6117c8aa-81fd-4e69-9ae0-e9f77d79178d)

5. Add the following permissions:
    - **Policy.Read.All**
![Screenshot 2024-08-13 at 5 25 47 PM](https://github.com/user-attachments/assets/44a426a9-b660-4506-9c63-6bad8d9f4b78)

    - **Policy.ReadWrite.ConditionalAccess**
![Screenshot 2024-08-13 at 5 26 01 PM](https://github.com/user-attachments/assets/545710a3-ee1d-4128-81a7-c7e31641f027)

6. Click **Add permissions**.
7. Click **Grant admin consent for [your organization]** to apply the permissions.
![Screenshot 2024-08-13 at 5 26 38 PM](https://github.com/user-attachments/assets/82f28115-8799-4a31-abc6-3b5fdfb61abe)


## Step 3: Generate a Client Secret

1. In your newly registered application, go to **Certificates & secrets** in the left sidebar.
![Screenshot 2024-08-13 at 5 37 36 PM](https://github.com/user-attachments/assets/9062ae26-9321-4aa5-a90a-7d2d5d12eeee)

2. Click on **New client secret**.
![Screenshot 2024-08-13 at 5 38 10 PM](https://github.com/user-attachments/assets/3a515d3d-9d55-4bd4-ab4a-11a0b9b3e46a)

3. Add a description and choose the expiration period for the secret.
4. Click **Add**.
5. Copy the generated secret value immediately and keep it secure, as it will not be displayed again.
![Screenshot 2024-08-13 at 5 38 33 PM](https://github.com/user-attachments/assets/9be496db-df2d-4839-88eb-33a415ff4673)


## Step 4: Retrieve Your Azure Client ID and Tenant ID

You'll need to know your Azure Client ID and Tenant ID to complete the integration.

1. Go back to the overview of your app.
2. From the overview page note down your **Tenant ID** and **Client id**.
![Screenshot 2024-08-14 at 12 00 05 PM](https://github.com/user-attachments/assets/adc3bea3-d106-45ce-8ce2-dc8e457942b7)


## Step 5: Create a Trusted Named Location

Create a trusted named location to be used in your conditional access policy.

1. Go back to **Microsoft Entra ID**.
2. Select **Security**.
![Screenshot 2024-08-14 at 12 33 48 PM](https://github.com/user-attachments/assets/52b9e63c-b64d-4955-9477-140416c19453)

3. Click **Named locations**.
![Screenshot 2024-08-14 at 12 34 05 PM](https://github.com/user-attachments/assets/c3312cc7-9303-44b0-94c2-2ef8f64ef4cc)

3. Click **IP ranges location**.
![Screenshot 2024-08-14 at 12 35 50 PM](https://github.com/user-attachments/assets/c3d83390-6f9b-4ff2-bf5d-38109e45830a)

4. Provide a name for the location (e.g., “EDAMAME Security IP CAC - Trusted”).
5. Add a dummy IP address (e.g., `192.168.1.1/32`).
6. Click **Create**.

## Step 6: Disable Security Defaults

If Security Defaults are enabled, you need to disable them to set up Conditional Access policies.

1. Go back to **Microsoft Entra ID**.
2. Select **Properties** under **Manage**.
3. Click **Manage Security Defaults** at the bottom of the page.
4. Set **Enable Security Defaults** to **No**.
5. Click **Save**.

## Step 7: Create a Conditional Access Policy

Now, create a Conditional Access policy to control access based on the trusted IP location.

1. Go back to **Microsoft Entra ID**.
2. Select **Security** > **Conditional Access**.
![Screenshot 2024-08-14 at 2 43 27 PM](https://github.com/user-attachments/assets/7c70ac41-8166-4140-8cc4-3613a62338b3)

3. Click **New policy**.
![Screenshot 2024-08-14 at 2 43 42 PM](https://github.com/user-attachments/assets/4ed44b87-226b-4515-b45d-dff79f13bf27)

4. Provide a name for the policy.
5. Under **Assignments**:
    - **Users and groups**: Select the user(s) or group(s) this policy will apply to (e.g., jdoe@acme.cpm).
![Screenshot 2024-08-14 at 2 45 30 PM](https://github.com/user-attachments/assets/3dbf74e1-e2a1-4da7-97fb-e7275b5011dc)

    - **Cloud apps or actions**: Select **Select apps** and choose the specific apps (e.g., Microsoft Teams).
![Screenshot 2024-08-14 at 2 46 13 PM](https://github.com/user-attachments/assets/1625fb42-1e39-4ef7-a716-d2a582512ad2)

    - **Conditions**: Set **Locations** to include the trusted location you created earlier.
![Screenshot 2024-08-14 at 2 46 53 PM](https://github.com/user-attachments/assets/db15cee3-54a0-4893-a9d6-9ae7f0d25367)

6. Under **Access controls**:
    - **Grant**: Select **Block access**
![Screenshot 2024-08-14 at 2 47 49 PM](https://github.com/user-attachments/assets/2f29403a-2b64-45f2-8e66-489d0c3931d6)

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