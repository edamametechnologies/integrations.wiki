Welcome to the detailed guide on creating JSON configurations for effectively managing IP/MAC allow lists on our platform. This documentation is designed to help you understand how to craft a JSON configuration for adding or deleting IP/MAC addresses from allow lists using our API, ensuring secure and efficient access control.

## **Introduction**

Our platform provides a flexible way to manage IP/MAC allow lists by allowing users to create custom JSON configurations. These configurations can specify actions to add or delete IP/MAC addresses based on dynamic user information and environmental variables. Whether you're using REST or GraphQL APIs, this guide will assist you in setting up your configuration accurately.

This page is the schema reference. If you have not yet decided which device
identifier your provider should match on, or whether it can be integrated at all,
read [Integration principles and architecture](Integration-principles-and-architecture)
first — it covers the design decisions this schema then expresses.

## **JSON Configuration Structure**

The heart of managing allow lists is the JSON configuration you create. This JSON outlines the criteria and actions for adding or removing entries from the allow list, tailored to specific events or criteria like user information changes.

### **Top-level fields**

| Field | Required | Type | Purpose |
|---|---|---|---|
| `selector` | Yes | string | Which device attribute the action operates on |
| `trigger_type` | Yes | string | `Group` (replace the whole list) or `User` (per-device) |
| `auth` | No | object | Fetch a token before running the actions |
| `add_action` | Yes | object | What to do when a device becomes compliant |
| `delete_action` | Only when `trigger_type` is `User` | object | What to do when a device stops being compliant |

`selector` and `trigger_type` are parsed case-insensitively, so `"Ip"` and `"ip"`, `"Group"` and `"group"` are equivalent. Any other value rejects the whole configuration.

### **Example of a Complete JSON Configuration**

Below is an example using GraphQL for the add action and REST for the delete action.

```json
{
  "selector": "Ip",
  "trigger_type": "User",
  "add_action": {
    "graphql": [
      {
        "graphql_type": "Mutation",
        "url": "https://api.github.com/graphql",
        "headers": {
          "Authorization": "Bearer ${SECRETS.accessToken}",
          "User-Agent": "rust"
        },
        "query": "...",
        "variables": {
          "clientMutationId": "${ENV.user.deviceId}",
          "allowListValue": "${ENV.user.ip}",
          "isActive": true,
          "ownerId": "${SECRETS.ownerId}"
        }
      }
    ]
  },
  "delete_action": {
    "rest": [
      {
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
          "ipRanges": [
            {
              "@odata.type": "#microsoft.graph.iPv4CidrRange",
              "cidrAddress": "${ENV.user.ip}"
            }
          ]
        }
      }
    ]
  }
}
```

> **`rest` and `graphql` inside an action are always arrays.** Even for a single
> request, write `"rest": [ { ... } ]`, not `"rest": { ... }`. A bare object fails
> to deserialize and the trigger aborts. Multiple entries run in order, which is how
> a two-step provisioning flow (create the object, then reference it in a group) is
> expressed. The one exception is `auth`, where `rest` is a single object — see
> [Configuring Authentication](#configuring-authentication).

### **Exploring the Trigger_type**

The **`trigger_type`** field helps decide how to update the allow list:

- **Group**: Updates the entire list whenever there's a change.
    - Only the **`add_action`** is needed here, as the list is entirely replaced.
    - Combine with an `${ENV.internal.*}` placeholder to receive the whole current allow list — see [Whole-list placeholders](#whole-list-placeholders-envinternal).
- **User**: Targets the specific user who has changed.
    - Requires both **`add_action`** and **`delete_action`**.

### **Understanding the Selector**

The **`selector`** field determines which device attribute is selected when the platform needs the device's identity. It supports:

| Value | Aliases | Meaning |
|---|---|---|
| `Ip` | | IPv6 if the device has one, otherwise IPv4 |
| `IPv4` | `ip4` | The device's IPv4 address |
| `IPv6` | `ip6` | The device's IPv6 address |
| `Mac` | | The device's MAC address |
| `Ips` | | Both IPv4 and IPv6, as two separate operations |

`Ips` exists for providers that are mid-migration to dual-stack support: the delete
path runs once for the IPv6 address and once for the IPv4 address.

### **Configuring Authentication**

To ensure secure communication with external services, you may need to authenticate your requests by obtaining a token from an identity provider. This step is crucial when your actions—such as adding or deleting IP/MAC addresses—require authenticated access. Our platform accommodates this through the **`auth`** component, specifically designed for REST requests at the moment.

### How It Works

The **`auth`** component simplifies the process of fetching an authentication token and then using it for subsequent API calls. Currently, this feature is supported exclusively for REST-based configurations. Here's a quick guide on how to set it up:

1. **Configure the Authentication Request:** You'll start by defining a REST request that reaches out to your identity provider to obtain the token. This involves specifying the request type, the URL, necessary headers, and the request body with your credentials and required information.
2. **Specify the Token Export:** After successfully receiving the authentication token, you need to instruct the engine where to find this token in the response. This is done by specifying an **`export`** attribute, which points to the exact field in the response body containing the token.

Both `rest` and `export` are mandatory when you use the custom form: a missing
`export` fails the trigger before any request is sent.

### Example: Integrating with Azure AD

Below is a tailored example for setting up authentication with Azure Active Directory (Azure AD), a common scenario for many applications:

```json
"auth": {
    "rest": {
        "rest_type": "Post",
        "url": "https://login.microsoftonline.com/${SECRETS.tenant_id}/oauth2/v2.0/token",
        "headers": {
            "Content-Type": "application/x-www-form-urlencoded"
        },
        "body": {
            "client_id": "${SECRETS.client_id}",
            "scope": "https://graph.microsoft.com/.default",
            "client_secret": "${SECRETS.client_secret}",
            "grant_type": "client_credentials"
        }
    },
    "export": "access_token"
}
```

This configuration sends a POST request to Azure AD's token endpoint with the necessary credentials. Upon success, it extracts the `access_token` from the response, ready to be used for your add or delete actions.

Note that `auth.rest` is a **single object**, unlike the arrays used by
`add_action` and `delete_action`. The `auth` step is always exactly one request.

### Built-in authentication

Some providers need a token that cannot be expressed as a plain REST call — for
example a signed JWT assertion. For those, `auth` takes a built-in name instead of
a request:

```json
"auth": {
    "internal": "google_auth"
}
```

`google_auth` is the only built-in today. It signs a service-account assertion using
the `private_key` and `client_email` secrets stored on the integration, so those two
secrets must be present. Any other name fails the trigger.

### **Utilizing the Authentication Token in Your Configuration**

After setting up the **`auth`** component to fetch an authentication token, the token becomes readily available for use within your JSON configuration, similar to how you would use user-specific environment variables or even the secrets variables.

### How to Use the Authentication Token

Once the authentication process is complete, the obtained token is accessible via a special environment variable syntax: `${ENV.auth}`. This allows you to dynamically insert the authentication token into your API requests, ensuring that your actions—whether adding or deleting IP addresses—are authenticated and authorized.

### Token Integration Example

After configuring the **`auth`** component as previously described, you can incorporate the authentication token into subsequent API calls by referencing `${ENV.auth}`. Here's an example of how to use the token in a REST request header for authentication:

```json
"add_action": {
    "rest": [
        {
            "rest_type": "POST",
            "url": "https://api.example.com/modifyList",
            "headers": {
                "Authorization": "Bearer ${ENV.auth}",
                "Content-Type": "application/json"
            },
            "body": {}
        }
    ]
}
```

### **Configuring Add and Delete Actions**

Actions define how to respond to changes. They can be specified for adding or deleting IP/MAC addresses from the allow list.

Each action takes exactly one of three forms:

| Form | Shape | Use when |
|---|---|---|
| REST | `{"rest": [ ... ]}` | The provider exposes a plain HTTP API |
| GraphQL | `{"graphql": [ ... ]}` | The provider exposes a GraphQL endpoint |
| Built-in | `{"internal": { "name": "...", ... }}` | The provider needs read-modify-write logic that JSON cannot express |

### Add Action

The **`add_action`** section specifies how to add an IP/MAC address to the allow list:

- **REST Configuration** involves specifying the request type (e.g. PATCH), the endpoint URL, headers (including authorization and content type), and the body of the request which contains the data to be sent.
- **GraphQL Configuration** requires setting the type of operation (Mutation or Query), the endpoint URL, headers, the GraphQL query or mutation, and variables that will be passed with the query.

### Delete Action

The **`delete_action`** mirrors the **`add_action`** in structure, offering REST, GraphQL, and built-in options for removing a device from the allow list.

### Built-in actions

Some providers cannot be driven from JSON alone. Their API is replace-semantics
(so every write has to read the current state first, merge, and push the whole set
back), or the entry has to be located by a server-assigned id before it can be
removed. For those, the action names a compiled routine:

```json
"add_action": {
    "internal": {
        "name": "add_action_netbird",
        "description": "Add peerid(s) for the whitelist device",
        "variables": {
            "devices": "${ENV.internal.netbird_ip}"
        }
    }
}
```

The `name` selects the routine; the remaining fields are its inputs, and differ per
routine. Placeholders inside them are interpolated exactly as anywhere else.

| Name | Kind | Inputs | Required secrets |
|---|---|---|---|
| `add_action_netbird` | add | `variables.devices` | `accessToken`, `groupId`, `baseUrl` |
| `add_action_tailscale` | add | `variables.devices` | `accessToken`, `organizationName`, `baseUrl` |
| `delete_action_github` | delete | none (uses `selector`) | `accessToken`, `organizationName` |

An unrecognised `name` is skipped: the trigger reports success while doing nothing.
Check the spelling against this table.

## **REST Configuration**

The REST component allows you to perform actions through RESTful API calls. Each entry in the `rest` array is one request:

| Field | Required | Notes |
|---|---|---|
| `rest_type` | Yes | `POST`, `GET`, `PUT`, `PATCH`, `DELETE`. Accepted upper-case, capitalised, or lower-case (`POST`, `Post`, `post`) |
| `url` | Yes | Fully qualified endpoint |
| `headers` | Yes when `body` is set on a non-GET request | Key-value pairs |
| `body` | No | JSON payload, matching the provider's schema. Ignored on GET |
| `bypass_error` | No | `true` treats a non-2xx response as success and continues |
| `bypass_certificate` | No | `true` skips TLS certificate validation |

`bypass_error` and `bypass_certificate` both weaken guarantees and should be the
exception:

- **`bypass_error`** makes a request fire-and-forget. Use it only for a step that is
  genuinely idempotent-or-already-done, such as a create call that legitimately
  conflicts on the second run. It also hides real failures — a misconfigured URL,
  an expired token, or a rejected payload all look like success — so never put it on
  the step that actually grants or revokes access.
- **`bypass_certificate`** is for appliances serving a self-signed certificate on a
  private management interface. It disables the check entirely, so do not use it
  against a public API.

### Rest example

```json
"rest": [
  {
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
]
```

## **GraphQL Configuration**

GraphQL is a query language for APIs that allows clients to request exactly the data they need. Each entry in the `graphql` array is one operation:

| Field | Required | Notes |
|---|---|---|
| `graphql_type` | Yes | `Mutation` or `Query`. **Case-sensitive**, unlike `rest_type` |
| `url` | Yes | The single GraphQL endpoint |
| `headers` | Yes | Key-value pairs, including authorization and content type |
| `query` | Yes | The query or mutation string |
| `variables` | Yes | Values referenced by the query. Use `{}` if there are none |

### **GraphQL Example**

Here's a GraphQL configuration example to add an IP address to an allow list:

```json
"graphql": [
  {
    "graphql_type": "Mutation",
    "url": "https://api.github.com/graphql",
    "headers": {
      "Authorization": "Bearer ${SECRETS.accessToken}",
      "User-Agent": "MyApp"
    },
    "query": "mutation ($input: CreateIpAllowListEntryInput!) { createIpAllowListEntry(input: $input) { clientMutationId ipAllowListEntry { id allowListValue isActive createdAt } } }",
    "variables": {
      "clientMutationId": "${ENV.user.deviceId}",
      "allowListValue": "${ENV.user.ip}",
      "isActive": true,
      "ownerId": "${SECRETS.ownerId}"
    }
  }
]
```

## **Utilizing Environment Variables**

Environment variables (**`${ENV.user.attribute}`**) allow for dynamic data inclusion in your JSON configuration, enabling you to personalize actions based on the device's specific information.

Here is the complete list of available attributes:

| Placeholder | Value |
|---|---|
| `${ENV.user.deviceId}` | The device's EDAMAME identifier |
| `${ENV.user.ip}` | IPv6 if the device has one, otherwise IPv4 |
| `${ENV.user.ipv4}` | The device's IPv4 address |
| `${ENV.user.ipv6}` | The device's IPv6 address |
| `${ENV.user.mac}` | The device's MAC address |
| `${ENV.user.username}` | The user's username |
| `${ENV.user.peerIds.<key>}` | A vendor peer identifier reported by the EDAMAME agent — see below |

Attribute names are **case-sensitive and spelled exactly as above**. `deviceId` in
particular is camelCase: `${ENV.user.device_id}` is not an attribute, and resolves
to an empty string rather than raising an error. If a placeholder silently produces
an empty value, check its spelling here first.

An attribute the device does not have — no IPv6, no MAC — also resolves to an empty
string. Where an empty value would be invalid for the provider, prefer `Ip` over
`IPv6` in the selector, or make the field conditional on the provider's side.

### Vendor peer identifiers

For VPN and ZTNA providers, the identity that matters is not an IP but the vendor's
own peer identifier. The EDAMAME agent discovers these from the vendor client
installed on the device and reports them alongside the rest of the device's posture,
namespaced by vendor:

```json
"device": {
  "id":       "${ENV.user.peerIds.netbird/netbirdIp}",
  "hostname": "${ENV.user.peerIds.netskope/hostname}"
}
```

The keys are contributed by the agent, so a device only has the keys for the vendor
clients actually present on it. A key the agent did not report resolves to an empty
string. Two consequences worth designing around:

- The vendor's client must be installed **and signed in** on the device before its
  peer identifier exists at all.
- The EDAMAME agent needs elevated privileges to read some of these stores. Without
  them the device reports no peer identifiers, which is indistinguishable from
  "vendor client not installed".

### Whole-list placeholders (`${ENV.internal.*}`)

`Group` configurations push the entire current allow list on every change rather
than a single device. The list itself cannot be written by hand, so the platform
generates it and substitutes it in, already formatted for the provider's API:

```json
"body": {
  "member": "${ENV.internal.fortigate_mac}"
}
```

| Placeholder | Produces |
|---|---|
| `${ENV.internal.azure_ip_ranges}` | The allow list as Microsoft Graph CIDR range objects |
| `${ENV.internal.google_ip}` | The allow list formatted for Google Cloud access levels |
| `${ENV.internal.gitlab_ip}` | The allow list formatted for the GitLab group API |
| `${ENV.internal.netbird_ip}` | The NetBird peer identifiers of every compliant device |
| `${ENV.internal.tailscale_ids}` | The Tailscale device identifiers of every compliant device |
| `${ENV.internal.fortigate_mac}` | The FortiGate address-object names of every compliant device |

These behave differently from `${ENV.user.*}` in three ways:

1. **They replace the whole field, not part of it.** The placeholder must be the
   entire value of the JSON field. `"member": "${ENV.internal.fortigate_mac}"` works;
   `"member": "prefix-${ENV.internal.fortigate_mac}"` does not.
2. **They substitute structure, not text.** The result is usually a JSON array, so
   the field ends up holding an array even though you wrote a string.
3. **An unknown name is not an error.** It substitutes the literal string
   `"Unknown placeholder"`, which the provider will then reject with a confusing
   message. Check the name against the table above.

## **Securing with Environment Secrets**

Use environment secrets (**`${SECRETS.KEY}`**) to securely incorporate sensitive information like access tokens into your JSON configuration without exposing them directly within the configuration file. The keys available are the ones stored on the integration when it was created in [EDAMAME Hub](https://hub.edamame.tech), so a configuration and the integration form that feeds it have to agree on their names.

Secrets are interpolated everywhere: in `url`, in `headers`, in `body`, and in
GraphQL `variables`. That makes them usable for non-secret per-tenant values too —
an appliance hostname or a group name — which is why configurations such as
FortiGate's reference `${SECRETS.fortigateUrl}` and `${SECRETS.groupName}`.

## **Provider-specific behaviour**

A small number of adjustments are applied by the platform rather than expressed in
the JSON. They exist because the provider's API demands them, and knowing about them
avoids chasing a value that does not look like what the configuration asked for:

- **GitHub** requires IPv4 entries to be CIDR ranges, so `${ENV.user.ip}` and
  `${ENV.user.ipv4}` are emitted as `<address>/31` for GitHub integrations. The
  matching delete path applies the same suffix so the entry can still be found.
