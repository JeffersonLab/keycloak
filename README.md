# keycloak [![Docker](https://img.shields.io/docker/v/jeffersonlab/keycloak?sort=semver&label=DockerHub)](https://hub.docker.com/r/jeffersonlab/keycloak)
Configurable [Keycloak](https://www.keycloak.org/) Docker image and bash setup scripts.

---
 - [Overview](https://github.com/JeffersonLab/keycloak#overview)
 - [Quick Start with Compose](https://github.com/JeffersonLab/keycloak#quick-start-with-compose) 
 - [Configure](https://github.com/JeffersonLab/keycloak#configure)
 - [Release](https://github.com/JeffersonLab/keycloak#release)
---

## Overview
This project provides a docker image which extends the production-oriented [keycloak](https://quay.io/repository/keycloak/keycloak) and adds features for development and testing.   The Jefferson Lab image sets up a Docker healthcheck and Docker entrypoint, installs client tools (see [kc-lib.sh](https://github.com/JeffersonLab/keycloak/blob/main/scripts/kc-lib.sh)), and adds some default configuration for the Jefferson Lab environment.  The entrypoint integrates with the healthcheck such that the container is "healthy" only when keycloak is both running and configured.  Configuration is supported via environment variables and a conventional directory named `/container-entrypoint-initdb.d` of bash scripts that can be overwritten by mounting a volume.

- 1.x version based on Keycloak 20.x
- 2.x version based on Keycloak 26.x

## Quick Start with Compose
1. Grab project
```
git clone https://github.com/JeffersonLab/keycloak
cd keycloak
```
2. Launch [Compose](https://github.com/docker/compose)
```
docker compose up
```
3. Navigate to admin console
```
http://localhost:8081/auth
```
*Note*: Login with username `admin` and password `admin` 

## Configure
Mount a volume at `/container-entrypoint-initdb.d` containing bash scripts to run, ordered by name ascending.  See [example](https://github.com/JeffersonLab/keycloak/tree/main/container/keycloak/initdb.d).  Mount a subdirectory (e.g. `99-conf.d`) or individual files in this location to keep default config as overriding the `/container-entrypoint-initdb.d/` will overwrite the default configuration.

Environment variables:
| Name | Description |
|------|-------------|
| KC_FRONTEND_URL | Front end scheme, hostname, port, and relative path |
| KC_BACKEND_URL | Back end scheme, hostname, port, and relative path |
| KC_HTTP_RELATIVE_PATH | Relative path, probably must match KC_FRONTEND_URL and KC_BACKEND_URL |
| KC_BOOTSTRAP_ADMIN_USERNAME | Admin username |
| KC_BOOTSTRAP_ADMIN_PASSWORD | Admin password |
| KC_CLIENT_NAME | Client ID, e.g. 'my-app'.   Used in creating client roles and service accounts | 
| KC_RESOURCE | Controls default role name prefix, e.g., ${KC_RESOURCE}-user.  Typically same as KC_CLIENT_NAME |
| KC_REDIRECT_URIS | Allowed redirect URIs for the client |
| KC_UPDATE_CLIENT_ROLES_MAPPER | If set to true, adds 'roles' claims to ID token and user info endpoint (optional) |
| KC_TOKEN_AUDIENCES | Space separated list of client IDs to name as audiences (`aud`) in the access tokens issued to the client, e.g. 'my-app' (optional).  Needed by an app that checks the audience of its bearer tokens, such as one on Wildfly with `verify-token-audience`: give its own client, and each client that calls it, the app's client ID here |
| KC_ASSIGNED_REALM_ROLES | Space separated listed of realm roles assigned to client's service account.  Created if missing. |
| KC_PROVIDES_CLIENT_ROLES | Space separated listed of client roles (e.g, 'role') to create that are associated with this client.  Assigned as 'client_id/role'. |
| KC_ASSIGNED_CLIENT_ROLES | Space separated listed of client roles (e.g, 'client_id/role') assigned to client's service account.  NOT created if missing. |
| KC_PROVIDER_ID | The LDAP provider's component ID (optional).  Defaults to 22 characters derived from KC_REALM, the same on every install.  Must be a UUID or exactly 22 letters, digits, `_` and `-`.  See [Notes on LDAP](https://github.com/JeffersonLab/keycloak#configure) |
| KC_TRUST_EMAIL | Trust Email switch of the identity provider that `create_idp` creates, true or false (optional).  Unset leaves Keycloak's default, off.  See [Notes on Identity Providers](https://github.com/JeffersonLab/keycloak#configure) |
| KC_FULL_SCOPE_ALLOWED | If set to false, `create_client` turns off the client's deprecated `Full scope allowed` switch, after mapping the roles its tokens can carry (optional).  Unset leaves Keycloak's default, on.  See [Notes on Token Roles](https://github.com/JeffersonLab/keycloak#configure) |
| KC_SCOPE_REALM_ROLES | With KC_FULL_SCOPE_ALLOWED=false, space separated list of the only realm roles the client's tokens can carry, besides those its service account has (optional).  Unset means every realm role.  They must exist |
| KC_SCOPE_CLIENT_ROLES | With KC_FULL_SCOPE_ALLOWED=false, space separated list of other clients' roles (e.g, 'client_id/role') that the client's tokens can carry (optional).  They must exist |
| KC_SKIP_DEFAULT_SETUP | If set to true, skips the default setup scripts (the unmodified copies of [defaults](https://github.com/JeffersonLab/keycloak/tree/main/scripts/defaults) in `/container-entrypoint-initdb.d`), so Keycloak starts with only the master realm and bootstrap admin.  Other scripts in `/container-entrypoint-initdb.d` still run (optional) |

**Notes on Default Configuration:**
- Additional environment variables are set in [00_config.env](https://github.com/JeffersonLab/keycloak/blob/main/scripts/defaults/00_config.env).  These can only be overridden by replacing this file or providing an additional env file to be sourced after.
- Each client will use the same client_secret: `yHi6W2raPmLvPXoxqMA7VWbLAA2WN0eB`
- Four users are created all with the password `password`: jadams, jdoe, jsmith, and tbrown
- All users have ${KC_RESOURCE}-user role.  jdoe and tbrown have ${KC_RESOURCE}-admin role
- Client has KC_UPDATE_CLIENT_ROLES_MAPPER unset by default
- The client's service account can read users and roles with the Admin REST API.  Keycloak 26.8.2 and later accept only tokens with the `kc-admin-api` client scope there, which `create_client` adds.  It is in the tokens of users who log in through the client too, so the Admin API accepts those with whatever admin roles the user has, as it did before 26.8.2.  For a client created on an earlier version, run `add_admin_api_scope` (see Notes on Client Tools)
- Keycloak 26.8.0 and later log a `Full scope allowed` deprecation warning each time they issue a token to a client that `create_client` made.  It is expected: that switch is on by default, and nothing stops working until a future Keycloak removes it.  Set `KC_FULL_SCOPE_ALLOWED=false` to turn it off, or see [Notes on Token Roles](https://github.com/JeffersonLab/keycloak#configure) for a client that exists already.  To silence the warning until then, set the container's environment variable `KC_LOG_LEVEL` to `info,org.keycloak.protocol.oidc.endpoints.TokenEndpoint.full-scope-allowed:error`

**Notes on Setup and Persistence:**
- The setup scripts run once, after Keycloak first starts, and then the entrypoint writes a `setup-complete` marker file.  The container is healthy only once the marker exists and Keycloak responds at KC_BACKEND_URL.
- With the default embedded (dev-file) database the marker is written to `/opt/keycloak/data/setup-complete`, next to the database.  If you mount a volume at `/opt/keycloak/data`, a recreated container keeps its realm and skips setup.  Without a volume, a new container starts fresh and runs setup again.
- With an external database (e.g. `KC_DB=oracle`) the marker is written to `/opt/keycloak/setup-complete`, in the container itself, so a recreated container runs the setup scripts again against the existing database.  Set `KC_SKIP_DEFAULT_SETUP=true` (or make your own scripts idempotent) if the database outlives the container.
- Keycloak is the container's main process: the entrypoint runs the setup scripts in the background and replaces itself with Keycloak.  The container exits with Keycloak's status, so Docker restart policies (e.g. `restart: unless-stopped`) apply if Keycloak stops, and `docker stop` reaches Keycloak directly for a clean shutdown.

**Notes on Client Tools:**
- `/kc-lib.sh` holds the setup functions.  Source it from your own scripts and set the variables each function needs, as the [defaults](https://github.com/JeffersonLab/keycloak/tree/main/scripts/defaults) do, or run it with env files and the functions to call, in order: `/kc-lib.sh -e /my.env login create_realm create_client`.  It stops at the first function that fails.  `/kc-lib.sh --help` lists the functions and the variables each one needs.
- A function whose variables are missing says which, and returns non-zero; it never exits the shell that sourced the library.
- The older wrappers (`/realm-setup.sh`, `/client-setup.sh`, `/ldap-setup.sh`, ...) still take `ENV_FILE [FUNCTION]` and source `COMMON_ENV_FILE`, and run their default functions when none is named.  FUNCTION must be a `kc-lib.sh` function.

**Notes on Token Roles:**
- With a client's `Full scope allowed` switch on, its tokens carry every role the user has.  Keycloak deprecated the switch in 26.8.0 and will remove it.  With it off, tokens carry only the client's own roles and those the client has a scope mapping for; see "'Full scope allowed' switch on clients is deprecated" in Keycloak's [upgrading guide](https://www.keycloak.org/docs/latest/upgrading/index.html).
- `turn_off_full_scope` adds the mappings first and then turns the switch off, so no token is issued without its roles in between.  If a mapping fails, it leaves the switch as it was.  `create_client` runs it when `KC_FULL_SCOPE_ALLOWED` is false.  For a client that exists already, run it once, with the client's env file:
  ```
  /kc-lib.sh -e /my.env login turn_off_full_scope
  ```
- It maps the roles the client's service account has, and every realm role, or only those in `KC_SCOPE_REALM_ROLES`.  A role of another client that users have directly, not through a realm role, is left out unless `KC_SCOPE_CLIENT_ROLES` names it, so check which ones your application reads.
- **A realm role added later needs a mapping too.**  The mappings for every realm role are in one client scope, `all-realm-roles`, which the clients share.  After adding roles, run `map_all_realm_roles` once per realm, for any one of those clients.  After giving a service account a role of another client, run `turn_off_full_scope` again for its client.

**Notes on LDAP:**
- `create_ldap_storage_provider` names the provider `${KC_REALM}-ldap-provider`, and gives it a component ID from `KC_PROVIDER_ID` or else derived from `KC_REALM`.  With `KC_IMPORT` off, each user's ID (the `sub` claim) is `f:<component ID>:<username>`, which stays the same when Keycloak is reinstalled from scripts.  Changing the component ID changes every user's ID, which breaks clients that store it.
- Keycloak logs `The given key is not a valid key per specification` at each login when the component ID is not a UUID or exactly 22 characters of letters, digits, `_` and `-`.
- With `KC_IMPORT` off, users and their memberships are read from LDAP, but **you must sync new LDAP groups by hand**.  Keycloak's scheduled sync, which also creates roles, only runs with import on, and the admin console disables the provider's sync actions.  A new group has no Keycloak role until a sync runs or one of its members logs in.  After adding a group, or on your own schedule, call `run_user_storage_sync`, or sync only the role mapper, with your realm in place of `ace`:
  ```
  kcadm.sh create "user-storage/$(kcadm.sh get components -r ace -q name=ace-ldap-provider --fields id | jq -r .[0].id)/mappers/ace-ldap-role-mapper/sync?direction=fedToKeycloak" -r ace
  ```
  Syncing only adds roles: a role whose group was removed from LDAP stays in Keycloak until you delete it.
- For clients with `Full scope allowed` off, a new LDAP group needs a mapping as well as a sync, or its role stays out of their tokens, also when a member's login made the role.  Run both, once per realm, with the env file of any one of those clients and `KC_PROVIDER` set to the LDAP provider's name:
  ```
  /kc-lib.sh -e /my.env login run_user_storage_sync map_all_realm_roles
  ```

**Notes on Identity Providers:**
- `create_idp` creates a Keycloak OIDC identity provider, and `create_autolink_flow` a first login flow for it that links users to their existing accounts.  Keycloak 26.8.2 and later refuse to link, with "Invalid username or password", unless the provider reports the user's email as verified (the `email_verified` claim) or has Trust Email on.  Users who are already linked are not affected.
- `KC_TRUST_EMAIL=true` makes `create_idp` turn Trust Email on, so Keycloak takes the email addresses the provider supplies as verified.  Turn it on only where the provider establishes who owns those addresses, such as one whose users come from your organization's directory.  If users can enter an address there that nobody checks, leave it off: a user could be linked to someone else's account.
- To turn it on for a provider that exists already, with its alias and your realm in place of `my-idp` and `ace`:
  ```
  kcadm.sh update identity-provider/instances/my-idp -r ace -s trustEmail=true
  ```

## Release
1. Bump the version number in the VERSION file and commit and push to GitHub (using [Semantic Versioning](https://semver.org/)).
2. The [CD](https://github.com/JeffersonLab/keycloak/blob/main/.github/workflows/cd.yaml) GitHub Action should run automatically invoking:
    - The [Create release](https://github.com/JeffersonLab/container-workflows/blob/main/.github/workflows/gh-release.yaml) GitHub Action to tag the source and create release notes summarizing any pull requests.   Edit the release notes to add any missing details.
    - The [Publish docker image](https://github.com/JeffersonLab/container-workflows/blob/main/.github/workflows/docker-publish.yaml) GitHub Action to create a new demo Docker image.
