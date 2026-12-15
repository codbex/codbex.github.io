# Operations

The Operations perspective provides tools and views for inspecting and managing the runtime aspects of deployed application content in the system registry. It offers insights into various operational aspects such as published application content, configurations, loggers, extension points, extensions, deployed artefacts, and their state.

## Change a configuration value and the theme

<iframe width="100%" height="450" src="https://www.youtube.com/embed/o3PPq6YGGTE" frameborder="0" allowfullscreen></iframe>

How is a **codbex** product configured? And how do you make it look the way you like?

1. A product is configured with environment variables, set where the container is started. For example, an instance started with `DIRIGIBLE_BRANDING_NAME="Atlas Dev"` is named `Atlas Dev` in the top bar.
1. To see every setting, open the **Operations** perspective, and there the `Configurations` view.
1. The settings are in groups. Open **Branding & Theme**. Each row shows the value in effect, and its source. The name comes from the environment, while the logo next to it (`DIRIGIBLE_BRANDING_LOGO`) comes from the product itself.
1. The theme is your own choice. Open **Settings**, at the bottom of the perspective bar, and pick one, for example **Classic Dark**.
1. Go back to the **Workbench**. Every perspective now uses the theme you chose.

## Views and Functionality

### 1. Published Application Content

The Registry view displays a list of currently published application content in the system registry. It provides information about the published content name, version, deployment status, and other relevant details. Users can inspect the published content and perform operations such as starting, stopping, or redeploying applications.

### 2. Configurations

The Configurations view allows users to view configurations for deployed application content. It provides a centralized, read-only location to inspect every configuration setting, with its value in effect and its source. A value is changed where the container is started, by setting its environment variable.

### 3. Loggers Configurations

The Loggers Configurations view enables users to manage logging configurations for deployed application content. It allows users to specify logging levels, appenders, and other logging settings for different loggers within the application. Users can dynamically adjust logging configurations to control the verbosity and output of log messages.

### 4. Extension Points and Extensions

The Extension Points and Extensions view provides insights into the extension points defined in the system and their associated extensions. Users can explore available extension points, view registered extensions, and manage extension configurations. This view facilitates extensibility and customization of the system by allowing users to add or remove extensions as needed.

### 5. Deployed Artefacts and State

The Deployed Artefacts and State view offers visibility into the artefacts deployed in the system and their current state. It lists deployed artefacts such as tables, views, jobs, listeners, templates, configurations, and other resources, along with their deployment status and health indicators. Users can monitor the status of deployed artefacts and take corrective actions if needed.

## Benefits

- **Visibility**: Provides a comprehensive overview of the operational aspects of deployed application content and configurations.
  
- **Control**: Enables users to inspect, manage, and control various runtime aspects of the system, such as logging configurations and deployed artefacts.
  
- **Troubleshooting**: Facilitates troubleshooting and diagnostics by offering insights into the state and health of deployed application content and artefacts.

## Conclusion

The Operations perspective serves as a central hub for monitoring and managing the runtime aspects of deployed application content in the system registry. It empowers users to maintain system health, optimize performance, and ensure smooth operation of the platform.

