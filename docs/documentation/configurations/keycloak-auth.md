# Keycloak Authentication

These configuration options allow you to manage Keycloak authentication settings in the **codbex** platform. By default, Keycloak authentication is **disabled**. To enable it, you must activate the appropriate Spring profiles and provide the required credentials and configuration values.

## Keycloak

| Parameter                     | Description                                                  | Default*  |
|-------------------------------|--------------------------------------------------------------|-----------|
| **SPRING_PROFILES_ACTIVE**   | Specifies the active Spring profiles. Set to `common,keycloak,app-default` to enable Keycloak authentication. | `-`    |
| **DIRIGIBLE_KEYCLOAK_CLIENT_ID**  | The Client ID of your Keycloak application, used for OAuth2 client identification. | `-`   |
| **DIRIGIBLE_KEYCLOAK_CLIENT_SECRET**  | The Client Secret associated with the Keycloak client, used to authenticate the application with the Keycloak server. | `-`   |
| **DIRIGIBLE_KEYCLOAK_AUTH_SERVER_URL**  | The full URL to your Keycloak realm’s OpenID configuration endpoint _(e.g., `https://auth.eu1.codbex.com/auth/realms/platform`)_. | `-`   |
| **DIRIGIBLE_HOST**  | The public host of your application, used as the OAuth 2.0 redirect URI _(e.g., `https://your-app.eu1.codbex.com`)_. | `-`   |

::: info Keycloak Realm
The realm name in the Keycloak URL _(`.../realms/<realm-name>`)_ must match the one configured in your Keycloak admin console.
:::

## Sign in with Keycloak

<iframe width="100%" height="450" src="https://www.youtube.com/embed/LjbTQcnwaQM" frameborder="0" allowfullscreen></iframe>

A **codbex** product can leave the sign-in to your identity provider. Here it is Keycloak.

1. Open the product, and the browser lands on the sign-in page of Keycloak. The password is typed there. The product never sees it.
1. Sign in as a user of the Keycloak realm, for example `maria`. Keycloak sends the browser back, and she is in.
1. What she may do is decided in Keycloak, too: the Keycloak groups of a user are her roles. `maria` is in the groups `Developer` and `Operator`, so the **Workbench** opens for her.
1. The connection takes three settings, next to the Keycloak profile: the address of the realm (`DIRIGIBLE_KEYCLOAK_AUTH_SERVER_URL`), the client (`DIRIGIBLE_KEYCLOAK_CLIENT_ID`) and its secret (`DIRIGIBLE_KEYCLOAK_CLIENT_SECRET`). They are set as environment variables, as shown in the sample configuration below, and you can see them in the **Operations** perspective, in the `Configurations` view, in the **Authentication & Identity** group.
1. Sign out on the home page. It ends the session in Keycloak as well, so the next visitor has to sign in again.

## Sample Configuration

```shell
# Enable Keycloak authentication
export SPRING_PROFILES_ACTIVE=common,keycloak,app-default

# Keycloak Configuration
export DIRIGIBLE_KEYCLOAK_CLIENT_ID=your_keycloak_client_id
export DIRIGIBLE_KEYCLOAK_CLIENT_SECRET=your_keycloak_client_secret
export DIRIGIBLE_KEYCLOAK_AUTH_SERVER_URL=https://auth.eu1.codbex.com/auth/realms/platform

# Host Configuration
export DIRIGIBLE_HOST=https://your-app.eu1.codbex.com
```
