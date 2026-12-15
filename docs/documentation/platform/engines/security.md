# Security Engine

## Introduction

The Security Engine in the __codbex__ platform provides a comprehensive solution for securing applications, enforcing access constraints, and integrating with various authentication service providers. This documentation explores key features of the Security Engine, including its use of the Web Filer, configuration through `*.access` files, and support for plugins such as Keycloak, OAuth2, Azure, Google, and others.

## Security Engine Features

### Access Constraints

Security Engine utilizes the Web Filer underneath to enforce access constraints on REST paths and methods. This allows developers to define fine-grained access control rules based on the requirements of their applications.

Access constraints are defined in `*.access` files, allowing developers to specify rules for different REST paths and methods. These configuration files can be easily managed within the project structure.

Example `*.access` Configuration:

```json
{
   "constraints":[
      {
         "scope":"HTTP",
         "path":"/services/web/myproject/myfolder/myartifact1.txt",
         "method":"*",
         "roles":[
            "myrole1",
            "myrole2"
         ]
      },
      {
         "scope":"HTTP",
         "path":"/services/web/myproject/myfolder/myartifact2.txt",
         "method":"GET",
         "roles":[
            "myrole3",
            "myrole4"
         ]
      },
      {
         "scope":"HTTP",
         "path":"/public/web/myproject/myfolder/publicartifact.txt",
         "method":"GET",
         "roles":[
            "PUBLIC"
         ]
      },
      {
         "scope":"HTTP",
         "path":"/services/ts/myproject/**",
         "method":"POST",
         "roles":[
            "DEVELOPER"
         ]
      }
   ]
}
```

### Protect a URL with a role

<iframe width="100%" height="450" src="https://www.youtube.com/embed/xrW1FDcYCl4" frameborder="0" allowfullscreen></iframe>

Who may call your service? A Java controller, such as the one created from the **Hello World** template, is open to every signed-in user until you give it a rule. To protect it with a role:

1. Add the `@Roles` annotation to the method, with the name of the role: `manager`. It needs one import, `org.eclipse.dirigible.sdk.security.Roles`. Then save, which publishes the file.

    ```java
    import org.eclipse.dirigible.sdk.security.Roles;

    @Roles("manager")
    @Get
    public String greet() {
        return "Hello World!";
    }
    ```

1. A user who is signed in but is not a `manager`, for example `petar`, calls the service and is refused: `Forbidden`.
1. A group of your identity provider is a role here. `ivan` is in the group `manager` in Keycloak, so when he signs in and calls the same address, he gets the answer. See [Keycloak Authentication](../../configurations/keycloak-auth.md).

::: info
A user with the `DEVELOPER` or `ADMINISTRATOR` role passes every `@Roles` check. The built-in `admin` user holds all the predefined roles, so it passes too: use real users to try the rule.
:::

### Plugins for Authentication Service Providers

The Security Engine supports plugins for popular authentication service providers, enabling seamless integration with identity and access management systems. Plugins are available for Keycloak, OAuth2, Azure AD, Google, and other providers.

## Conclusion

The Security Engine in the __codbex__ platform provides a flexible and extensible framework for securing applications. By leveraging the Web Filer for access constraints, configuring security through `*.access` files, and integrating with authentication service providers through plugins, developers can implement robust security measures tailored to their specific needs.

