---
title: "Authentication Through Google"
linkTitle: "Google"
description: ""
date: 2020-09-30
draft: false
toc: true
weight: 2060
---

## Overview

Dex is able to use Google's OpenID Connect provider as an authentication source.

The connector supports Google Workspace hosted domains and group membership lookups.

## Configuration

```yaml
connectors:
- type: google
  id: google
  name: Google
  config:

    # Connector config values starting with a "$" will read from the environment.
    clientID: $GOOGLE_CLIENT_ID
    clientSecret: $GOOGLE_CLIENT_SECRET

    # Dex's issuer URL + "/callback"
    redirectURI: http://127.0.0.1:5556/dex/callback

    # Set the value of `prompt` query parameter in the authorization request
    # The default value is "consent" when not set.
    # promptType: consent

    # Google supports whitelisting allowed domains when using G Suite
    # (Google Apps). The following field can be set to a list of domains
    # that can log in:
    #
    # hostedDomains:
    #  - example.com

    # The Google connector supports whitelisting allowed groups when using G Suite
    # (Google Apps). The following field can be set to a list of groups
    # that can log in:
    #
    # groups:
    #  - admins@example.com

    # Optional settings for fetching groups with the Admin SDK.
    # serviceAccountFilePath: googleAuth.json
    # domainToAdminEmail:
    #   "*": super-user@example.com
    #   my-domain.com: super-user@my-domain.com
```

## Fetching groups from Google

With group fetching configured, Dex looks up memberships when a client requests the Dex `groups` scope or the connector has a `groups` allowlist.
To include nested memberships, set `fetchTransitiveGroupMembership: true` in the connector configuration.

Dex uses the Admin SDK when `domainToAdminEmail` contains an admin mapping or the deprecated `adminEmail` setting is set.
To switch to the Cloud Identity Groups API, remove both settings and `serviceAccountFilePath`.

### Cloud Identity Groups API

1. Enable the Cloud Identity API in the Google Cloud project for your OAuth client. [Google's setup guide](https://docs.cloud.google.com/identity/docs/how-to/setup)
2. Add these scopes under the Google connector's `config` block.

   ```yaml
   scopes:
     - profile
     - email
     - https://www.googleapis.com/auth/cloud-identity.groups.readonly
   ```

   Setting `scopes` replaces the defaults. Keep `email` because Dex uses the email address to look up memberships.

Cloud Identity returns groups whose membership the signed-in user can view.
This also applies when Dex follows nested groups. If you configure a `groups` allowlist, make sure users can see their membership in the groups that permit sign-in.

#### Switching an existing connector

Users whose existing Google grant lacks a scope accepted by Cloud Identity must sign in to Google again and grant group access.
Refreshing a token keeps the scopes from the original grant.

For connectors without an Admin SDK mapping, an existing `https://www.googleapis.com/auth/cloud-platform` scope also selects Cloud Identity for group lookups.
Enable the Cloud Identity API before upgrading Dex if clients request the Dex `groups` scope or the connector has a `groups` allowlist.

### Admin SDK

The Admin SDK uses a service account with domain-wide delegation and the `https://www.googleapis.com/auth/admin.directory.group.readonly` scope.

To get group fetching set up:

1. Follow the [instructions](https://developers.google.com/admin-sdk/directory/v1/guides/delegation) to set up a service account with Domain-Wide Delegation
  - During service account creation, a JSON key file will be created that contains authentication information for the service account. This needs storing in a location accessible by Dex and you will set the `serviceAccountFilePath` to point at it.
  - When delegating the API scopes to the service account, delegate the `https://www.googleapis.com/auth/admin.directory.group.readonly` scope and only this scope. If you delegate more scopes to the service account, it will not be able to access the API.
2. Enable the [Admin SDK](https://console.developers.google.com/apis/library/admin.googleapis.com/)
3. Add the `serviceAccountFilePath` and `domainToAdminEmail` configuration options to your Dex config.
  - `serviceAccountFilePath` should point to the location of the service account JSON key file
  - `domainToAdminEmail` should map the base domain to the email address of a Google Workspace user with a minimum of the `Groups Reader (BETA)` Role assigned. The service account you created earlier will impersonate this user when making calls to the admin API. A valid user should be able to retrieve a list of groups when [testing the API](https://developers.google.com/admin-sdk/directory/v1/reference/groups/list#try-it).

## Consent Screen

Dex will set `prompt=consent` by default when redirecting users to Google's
authorization endpoint. This will force users to see the consent screen every
time they log in.

To change this behavior, you can set the `promptType` field in config file to
any OIDC-supported value. To skip the consent screen for every authorization
request, set `promptType` to `""` (empty string) to fall back to Google's
default behavior.
