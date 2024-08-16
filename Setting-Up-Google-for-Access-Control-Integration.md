## Overview

This guide will walk you through the steps to configure Google Cloud for use with our access control system, specifically focusing on setting up IP whitelists.

## Prerequisites

Before starting, ensure that you meet the following requirements:

- **Google Cloud Project**: You need access to a Google Cloud project where you have the necessary permissions to create and manage resources.
- **Admin Access**: Administrative privileges within the Google Cloud project and Google Workspace.

## Step 1: Create a Google Cloud Project
1. Log in to the [Google Cloud Project](https://console.cloud.google.com/).
2. Create a New Project: Click on the project dropdown at the top of the page.
![Screenshot 2024-08-16 at 2 16 56 PM](https://github.com/user-attachments/assets/0b79af70-e295-4a4d-972f-55a94696f6b0)

3. Select New Project.
![Screenshot 2024-08-16 at 2 17 22 PM](https://github.com/user-attachments/assets/a2587d83-0304-484d-8b55-00d579488824)

4. Enter a project name, choose a billing account, and click Create. (Do not forget to link your project to an organization)
![Screenshot 2024-08-16 at 2 17 59 PM](https://github.com/user-attachments/assets/6b454d0f-62f6-4aea-89a9-c2faddbb2179)


## Step 2: Enable the Access Context Manager API
1. Navigate to the API Library: In the Google Cloud Console, go to the Navigation menu > APIs & Services.
![Screenshot 2024-08-14 at 5 17 07 PM](https://github.com/user-attachments/assets/e880f51f-d303-4df4-a365-2835f8649b4f)

2. Go to the **Library** tab
![Screenshot 2024-08-14 at 5 18 10 PM](https://github.com/user-attachments/assets/09a3ede5-2422-4046-9e90-30839bda3533)

3. Enable the API: Search for Access Context Manager API. Click on it and then click Enable.
![Screenshot 2024-08-14 at 5 18 47 PM](https://github.com/user-attachments/assets/fb9a7155-b04c-4bf8-8b4e-336c61bb196e)

## Step 3: Create a Service Account with the Access Context Manager Editor Role
1. Create a Service Account: Go to IAM & Admin > Service Accounts.
![Screenshot 2024-08-15 at 8 51 59 PM](https://github.com/user-attachments/assets/b79af494-32c0-4daa-a8f3-948d1a3115de)

2.Click Create Service Account. Provide a name and description, then click Create and Continue. Take note of the associated **Client Email**.
![Screenshot 2024-08-15 at 8 52 18 PM](https://github.com/user-attachments/assets/ee3dd7ef-2b42-4980-b519-6218e50d102c)
![Screenshot 2024-08-15 at 8 52 48 PM](https://github.com/user-attachments/assets/91475acc-4f75-4c4c-ac16-4f6ae5de30f7)

3. Assign the Role: In the Role dropdown, select Access Context Manager Editor. Click Done. 
![Screenshot 2024-08-15 at 8 53 07 PM](https://github.com/user-attachments/assets/88d9e665-8d7f-486d-aed3-e288cee98e50)

4. Create a Key: Click on the newly created service account.
![Screenshot 2024-08-15 at 8 53 34 PM](https://github.com/user-attachments/assets/1747df0b-da1b-4c4c-b4ad-077f6ec0be1a)

5. Go to the Keys tab and click Add Key > Create New Key.
![Screenshot 2024-08-15 at 8 53 53 PM](https://github.com/user-attachments/assets/c3a7d8df-0ae2-41e0-8480-76f467915576)
![image](https://github.com/user-attachments/assets/7e3b6867-5798-42f2-81c6-d402999566c5)

6. Choose JSON and save the key file securely. You will need to use the **Private Key** in the JSON and **Client Email** later.
![Screenshot 2024-08-15 at 8 54 35 PM](https://github.com/user-attachments/assets/83fa77be-8225-444f-acb0-e1a09351abdb)


## Step 4: Bind the Service Account to Your Organization
1. Open a Cloud Shell: In the Google Cloud Console, click the Activate Cloud Shell button.
2. Run the Following Command: To allow the service account to manage resources beyond the project scope, run:
```bash 
gcloud organizations add-iam-policy-binding [ORGANIZATION_ID] --member=serviceAccount:[SERVICE_ACCOUNT_EMAIL] --role=roles/accesscontextmanager.policyEditor
```
![Screenshot 2024-08-16 at 2 21 03 PM](https://github.com/user-attachments/assets/6e32cc42-2b14-4cfc-b846-52bee283bcce)

Replace [ORGANIZATION_ID] with your organization ID and [SERVICE_ACCOUNT_EMAIL] with your service account **Client Email**.
To get the organization ID you can open a Cloud Shell and run:
```bash
gcloud organizations list
```

## Step 5: Create a Basic Access Level with a Dummy IP

1. Navigate to Access Levels: Visit the [Google Admin Console](https://admin.google.com) and go to Security > Context-Aware Access > Access Levels.
![Screenshot 2024-08-16 at 2 29 36 PM](https://github.com/user-attachments/assets/5d82d3a0-b75e-4b02-aa11-c3f985ffbec9)

2. Create a New Access Level: Click Create Access Level.
![Screenshot 2024-08-16 at 2 29 55 PM](https://github.com/user-attachments/assets/4193b9d5-1de2-4d9f-9afa-0508ecb74e74)
![Screenshot 2024-08-16 at 2 30 10 PM](https://github.com/user-attachments/assets/77074691-1aa7-443a-9f16-7b793f944f44)

3. Name and take note of the **Access Level** (e.g., "edamame_security_ip").
![Screenshot 2024-08-16 at 2 32 09 PM](https://github.com/user-attachments/assets/0ad7d6e9-d457-436d-b1fd-56d12de329bb)

4. Add a Basic context condition IP subnet like with a dummy ip for now: 8.8.8.8/32.
![Screenshot 2024-08-16 at 2 32 35 PM](https://github.com/user-attachments/assets/74a0e167-01d3-476a-b793-cbcc4827bee1)
![Screenshot 2024-08-16 at 2 32 51 PM](https://github.com/user-attachments/assets/f1d940bf-2dd7-441e-a5f8-71ce5a33cf1d)
![Screenshot 2024-08-16 at 2 33 21 PM](https://github.com/user-attachments/assets/4a5e3949-d95d-481a-949e-c140861e46e0)

5. Click Create and save the internal name (e.g., "edamame_security_ip_cac_n7e4mpvg").

## Step 6: Assign the Access Level to an Organizational Unit

1. Create or Select an Organizational Unit: In the Google Admin Console, go to Directory > Users > Organizational Units. Either create a new OU or select an existing one.
![Screenshot 2024-08-16 at 3 41 27 PM](https://github.com/user-attachments/assets/6f0ccf3f-0139-43bb-ba95-409e2b811ec6)
![Screenshot 2024-08-16 at 3 41 40 PM](https://github.com/user-attachments/assets/365761c4-73e6-4cbd-be0a-73ed6467a251)

2. Now associate the user(s) that you want to apply the access control in the Organizational Unit.
![Screenshot 2024-08-16 at 3 43 12 PM](https://github.com/user-attachments/assets/852ea440-39e2-4bdd-b547-62c5ffbdee20)
![Screenshot 2024-08-16 at 3 43 25 PM](https://github.com/user-attachments/assets/4d92c275-6a9c-4a78-99ad-43fcbc41c261
![Screenshot 2024-08-16 at 3 43 37 PM](https://github.com/user-attachments/assets/7655bb73-7dbf-40fb-9c3e-83bec36e9bec)
)

3.Now you need to set the application(s) and the Access level to the Organizational Unit: Go to Security > Access and data control > Context-Aware Access.
![Screenshot 2024-08-16 at 3 59 53 PM](https://github.com/user-attachments/assets/d4d2e872-d15d-49d0-ac33-27413d5e41d8)
![Screenshot 2024-08-16 at 4 00 05 PM](https://github.com/user-attachments/assets/337b21f8-1bc7-4df2-830c-ae424b3d7683)
First select your Organizational Unit
![Screenshot 2024-08-16 at 4 00 17 PM](https://github.com/user-attachments/assets/e8ed75da-6ba7-4be7-b469-698c93947cb8)
Select the app
![Screenshot 2024-08-16 at 4 00 43 PM](https://github.com/user-attachments/assets/fc6ab99b-b1a0-4ed3-9499-c15c238b91f0)
Select the Access levels
![Screenshot 2024-08-16 at 4 01 14 PM](https://github.com/user-attachments/assets/5ad015b0-2df1-4494-a3e9-132065bcc664)
Make a try before activating the access level
![Screenshot 2024-08-16 at 4 02 11 PM](https://github.com/user-attachments/assets/86602f58-51f3-4a02-b384-b086d4577d21)
![Screenshot 2024-08-16 at 4 03 17 PM](https://github.com/user-attachments/assets/6a485997-47ec-41c6-805d-e931788387c6)

## Step 7: Retrieve **Policy ID** Information

1. Get Your Organization ID: Open a Cloud Shell and run:
```bash
gcloud organizations list
```
2. Note the ID corresponding to your organization.
3. List Access Policies: In the Cloud Shell, run:
```bash
gcloud access-context-manager policies list --organization=[ORGANIZATION_ID]
```
4. Note the **Policy ID**.
![Screenshot 2024-08-16 at 4 07 54 PM](https://github.com/user-attachments/assets/11115a46-ce0e-4ee1-afe7-f658ab47cfc9)


## Step 8: Configure the Integration in EDAMAME Hub

1. Visit the [EDAMAME Hub](https://hub.edamame.tech).
2. Select your domain.
3. Navigate to the **Access Control** section.
4. Click on the **Integrations** tab.
5. Locate the Google integration and click **Set Up**.
6. Enter the **Policy ID**, **Access Level**, **Private Key**, and **Client Email** obtained in previous steps.
7. Click **Create Integration**.
8. If the credentials are correct, the integration will be successfully established.

## Final Step: Create Conditional Access Rules in EDAMAME Hub

With the integration now set up, you can proceed to create conditional access rules to secure your environment.

## Notes
Google endpoints are now in IPv6, this means that if the device running the EDAMAME app or CLI is behind an IPv6 router, the access control will drive access for each devices individually even if the router is configured with IPv4 NAT.