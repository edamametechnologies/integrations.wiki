# Configuration Guide for Conditional Access Control

Welcome to the detailed guide on creating JSON configurations for effectively managing IP/MAC allow lists on our platform. This documentation is designed to help you understand how to craft a JSON configuration for adding or deleting IP/MAC addresses from allow lists using our API, ensuring secure and efficient access control.

## **Introduction**

Our platform provides a flexible way to manage IP/MAC allow lists by allowing users to create custom JSON configurations. These configurations can specify actions to add or delete IP/MAC addresses based on dynamic user information and environmental variables. Whether you're using REST or GraphQL APIs, this guide will assist you in setting up your configuration accurately.

## **JSON Configuration Structure**

The heart of managing allow lists is the JSON configuration you create. This JSON outlines the criteria and actions for adding or removing entries from the allow list, tailored to specific events or criteria like user information changes.

### **Example of a Complete JSON Configuration**

Below is an example JSON with a Grapql for the add action and Rest for the delete action 

```json
{
  "selector": "Ip",
	"trigger_type": "User",
  "add_action": {
    "graphql": {
      "graphql_type": "Mutation",
      "url": "https://api.github.com/graphql",
      "headers": {
        "Authorization": "Bearer ${SECRETS.accessToken}",
        "User-Agent": "rust"
      },
      "query": "...",
      "variables": {
        "clientMutationId": "${ENV.user.device_id}",
        "allowListValue": "${ENV.user.ip}",
        "isActive": true,
        "ownerId": "${SECRETS.ownerId}"
      }
    }
  },
  "delete_action": {
    "rest": {
		  "rest_type": "PATCH",
		  "url": "https://graph.microsoft.com/v1.0/identity/conditionalAccess/namedLocations/${SECRETS.location_id}",
		  "headers": {
		    "Authorization": "Bearer ${SECRETS.access_token}",
		    "Content-Type": "application/json"
		  },
		  "body": {
		    "@odata.type": "#microsoft.graph.ipNamedLocation",
		    "displayName": "Office Location",
		    "isTrusted": true,
		    "ipRanges": [{
		      "@odata.type": "#microsoft.graph.iPv4CidrRange",
		      "cidrAddress": "${ENV.user.ip}"
		    }]
		  }
	}
}

```

### **Exploring the Trigger_type**

The **`trigger_type`** field helps decide how to update the allow list:

- **Group**: Updates the entire list whenever there's a change.
    - Only the **`add_action`** is needed here, as the list is entirely replaced.
- **User**: Targets the specific user who has changed.
    - Requires both **`add_action`** and **`delete_action`**.

### **Understanding the Selector**

The **`selector`** field is only used when an internal action is used to determines the attribute we gonna select when we need user's information. It supports several options:

- **Ipv4**: Targets the user's IPv4 address.
- **Ipv6**: Targets the user's IPv6 address.
- **Mac**: Targets the user's MAC address.
- **Ip**: Automatically chooses IPv6 if available; otherwise, falls back to IPv4.

### **Configuring Authentication**

To ensure secure communication with external services, you may need to authenticate your requests by obtaining a token from an identity provider. This step is crucial when your actions—such as adding or deleting IP/MAC addresses—require authenticated access. Our platform accommodates this through the **`auth`** component, specifically designed for REST requests at the moment.

### How It Works

The **`auth`** component simplifies the process of fetching an authentication token and then using it for subsequent API calls. Currently, this feature is supported exclusively for REST-based configurations. Here's a quick guide on how to set it up:

1. **Configure the Authentication Request:** You'll start by defining a REST request that reaches out to your identity provider to obtain the token. This involves specifying the request type, the URL, necessary headers, and the request body with your credentials and required information.
2. **Specify the Token Export:** After successfully receiving the authentication token, you need to instruct the engine where to find this token in the response. This is done by specifying an **`export`** attribute, which points to the exact field in the response body containing the token.

### Example: Integrating with Azure AD

Below is a tailored example for setting up authentication with Azure Active Directory (Azure AD), a common scenario for many applications:

```json
"auth": {
    "rest": {
        "rest_type": "POST",
        "url": "<https://login.microsoftonline.com/${SECRETS.tenant_id}/oauth2/v2.0/token>",
        "headers": {
            "Content-Type": "application/x-www-form-urlencoded"
        },
        "body": {
            "client_id": "${SECRETS.client_id}",
            "scope": "<https://graph.microsoft.com/.default>",
            "client_secret": "${SECRETS.client_secret}",
            "grant_type": "client_credentials"
        }
    },
    "export": "access_token"
},

```

This configuration sends a POST request to Azure AD's token endpoint with the necessary credentials. Upon success, it extracts the `access_token` from the response, ready to be used for your add or delete actions.

### **Utilizing the Authentication Token in Your Configuration**

After setting up the **`auth`** component to fetch an authentication token, the token becomes readily available for use within your JSON configuration, similar to how you would use user-specific environment variables or even the secrets variables.

### How to Use the Authentication Token

Once the authentication process is complete, the obtained token is accessible via a special environment variable syntax: `${ENV.auth}`. This allows you to dynamically insert the authentication token into your API requests, ensuring that your actions—whether adding or deleting IP addresses—are authenticated and authorized.

### Token Integration Example

After configuring the **`auth`** component as previously described, you can incorporate the authentication token into subsequent API calls by referencing `${ENV.auth}`. Here's an example of how to use the token in a REST request header for authentication:

```json
"add_action": {
    "rest": {
        "rest_type": "POST",
        "url": "<https://api.example.com/modifyList>",
        "headers": {
            "Authorization": "Bearer ${ENV.auth}",
            "Content-Type": "application/json"
        },
        "body": {
            // Your request body here
        }
    }
}

```

### **Configuring Add and Delete Actions**

Actions define how to respond to changes. They can be specified for adding or deleting IP/MAC addresses from the allow list.

### Add Action

The **`add_action`** section specifies how to add an IP/MAC address to the allow list. It can be configured for REST or GraphQL API calls, each with its unique properties:

- **REST Configuration** involves specifying the request type (e.g., PATCH), the endpoint URL, headers (including authorization and content type), and the body of the request which contains the data to be sent.
- **GraphQL Configuration** requires setting the type of operation (Mutation or Query), the endpoint URL, headers, the GraphQL query or mutation, and variables that will be passed with the query.

### Delete Action

The **`delete_action`** mirrors the **`add_action`** in structure, offering REST and GraphQL options for removing an IP address from the allow list. The configuration is similar, focusing on the endpoints and data necessary to perform the deletion.

## **REST Configuration**

The REST component allows you to perform actions through RESTful API calls, which are standard web requests that manipulate data based on the specified HTTP methods. Here's a closer look at each part of the REST configuration within your JSON:

- **rest_type**: This specifies the HTTP method to be used for the request. Common types include:
    - **`POST`**
    - **`PATCH`**
    - **`GET`**
- **url**: The endpoint URL where the API call should be directed. This should be a fully qualified URL to the API service that performs the action defined in your configuration.
- **headers**: A collection of key-value pairs that define the HTTP headers to be sent with your request.
- **body**: The payload of the request, typically in JSON format, which contains the data you're sending to the API. This should match the API's expected schema for the action you're performing.

### Rest example

```json
"rest": {
  "rest_type": "PATCH",
  "url": "https://graph.microsoft.com/v1.0/identity/conditionalAccess/namedLocations/${SECRETS.location_id}",
  "headers": {
    "Authorization": "Bearer ${SECRETS.access_token}",
    "Content-Type": "application/json"
  },
  "body": {
    "@odata.type": "#microsoft.graph.ipNamedLocation",
    "displayName": "Office Location",
    "isTrusted": true,
    "ipRanges": [{
      "@odata.type": "#microsoft.graph.iPv4CidrRange",
      "cidrAddress": "${ENV.user.ip}"
    }]
  }
}
```

## **GraphQL Configuration**

GraphQL is a query language for APIs that allows clients to request exactly the data they need, making it more efficient than traditional REST APIs for some use cases. In your JSON configuration, the GraphQL component is structured to define the type of operation, the endpoint, and the query or mutation along with its variables.

- **graphql_type**: Indicates whether the operation is a **`Query`** for retrieving data or a **`Mutation`** for creating, updating, or deleting data.
- **url**: The endpoint URL for the GraphQL API. Unlike REST, which might use multiple endpoints, GraphQL typically uses a single endpoint through which all queries and mutations are sent.
- **headers**: Similar to the REST component, this is a collection of key-value pairs for the HTTP headers, including authorization and content type.
- **query**: The actual GraphQL query or mutation string. This defines the structure of the request and specifies what data to fetch or manipulate.
- **variables**: An object that contains all the variables referenced in the query or mutation. This allows for dynamic data to be inserted into the query or mutation.

### **GraphQL Example**

Here's a GraphQL configuration example to add an IP address to an allow list:

```json
"graphql": {
  "graphql_type": "Mutation",
  "url": "https://api.github.com/graphql",
  "headers": {
    "Authorization": "Bearer ${SECRETS.accessToken}",
    "User-Agent": "MyApp"
  },
  "query": "mutation ($input: CreateIpAllowListEntryInput!) { createIpAllowListEntry(input: $input) { clientMutationId ipAllowListEntry { id allowListValue isActive createdAt } } }",
  "variables": {
    "clientMutationId": "${ENV.user.device_id}",
    "allowListValue": "${ENV.user.ip}",
    "isActive": true,
    "ownerId": "${SECRETS.ownerId}"
  }
}
```

## **Utilizing Environment Variables**

Environment variables (**`${ENV.user.attribute}`**) allow for dynamic data inclusion in your JSON configuration, enabling you to personalize actions based on the user's specific information.

Here is a list of the available attribute:

- **ipv4**: The user's IPv4 address.
- **ipv6**: The user's IPv6 address.
- **mac**: The user's MAC address.
- **ip**: Automatically chooses IPv6 if available; otherwise, falls back to IPv4.
- **username:** The user’s username

## **Securing with Environment Secrets**

Use environment secrets (**`${SECRETS.KEY}`**) to securely incorporate sensitive information like access tokens into your JSON configuration without exposing them directly within the configuration file.