You are free to run your own copy of FaqCheck using your own data, and to modify its source code to meet your needs. FaqCheck requires a PostgreSQL database to store all its information. The existing deployment uses [fly.io](https://fly.io) for hosting, and a new copy of the app can be set up on fly.io by modifying the `fly.toml` file at the root of the repository. Other hosting options such as Microsoft Azure/AWS/Digital Ocean are also possible -- contact @csboling if you are interested in running a copy.

## How it works

FaqCheck consists of an Elixir app written with the [Phoenix](https://www.phoenixframework.org/) web framework and uses a Postgres SQL database for storing data. It was deployed on fly.io by following [this guide](https://fly.io/docs/getting-started/elixir/). The application needs a number of secret values such as Microsoft API keys which are provided via environment variables using the `flyctl secrets` function. These variables are loaded in the [config/runtime.exs](https://github.com/csboling/faqcheck/blob/main/config/runtime.exs) configuration file.

When new changes to the code need to be published to the live application, `flyctl deploy` should take care of it -- this rebuilds the containers with the new version of the code and restarts the service.

To copy the application to a different fly.io domain, one would need to
- install `flyctl` create a new application via `flyctl apps create`, including an attached postgres database
- clone this git repository
- update the `app =` line of `fly.toml` to point to the new app designation
- configure each of the additional secret keys with `flyctl secrets set SECRET_NAME=value`

## Integrating with Microsoft

Many organizations use Microsoft's cloud to manage email, data, chat, etc. FaqCheck can be configured as an app in the Microsoft cloud tenant for an organization. This allows end users to sign in to FaqCheck using their existing Microsoft email account credentials and to add integrations with other Microsoft products like Teams and SharePoint.

### App registration and federated login

The first step is to set up FaqCheck as an application that is authorized to interact with your Microsoft cloud services. Once configured, this allows any user in your Microsoft tenant to sign in to FaqCheck using their Microsoft account. To only allow a specific group of users to sign in requires some additional configuration.

- Go to https://portal.azure.com and sign in with a Microsoft account that has read access to the resources you want to use.

- In the top bar, search for "App registrations".

- Click "New registration".

- Choose a name for the registered app (e.g. FaqCheck) and add a "Redirect URI" ending with `/microsoft-callback`. For instance, if your FaqCheck installation is accessible at `https://example.org/faqcheck`, use `https://example.org/faqcheck/microsoft-callback`.

#### Restricting the app to only be editable by some users

Searching for and exporting data does not require a sign-in; anyone who can reach the FaqCheck web interface or teams bot can make read-only use of the app. The default configuration described above allows anyone in your organization with a Microsoft account to sign in to FaqCheck and therefore edit data. You may wish to restrict who is able to sign in to the app so that only some users in your organization are able to edit data. This additional configuration is described by the Microsoft documentation [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-restrict-your-app-to-a-set-of-users).

### Permissions for SharePoint access

FaqCheck is able to retrieve agency information from an Excel spreadsheet stored in SharePoint. To do this, FaqCheck needs to be granted certain permissions to access Microsoft Graph. 

- After confirming the app registration details in the previous step, you will be taken to a new app registration detail page. We need to add a permission to indicate that the FaqCheck app is authorized to read SharePoint documents. On the left sidebar, click "API permissions".

- Under "Configured permissions", click "Add a permission".

- Click "Microsoft Graph", which is a combined data endpoint for retrieving data from SharePoint, Outlook Exchange, et cetera.

- You can either give FaqCheck "Delegated permissions", which means that the FaqCheck application will need a user to log in in order for FaqCheck to access data stored in Microsoft -- generally this means data can be retrieved from Microsoft automatically, but a user will have to initiate the request manually. This allows end users to select any spreadsheet they can view in SharePoint and ask FaqCheck to import data from it on their behalf.

- To list and read files in Sharepoint, FaqCheck needs the "Sites.Read.All" and "Files.Read" permissions. Check the box for these permission and then click "Add permissions" at the bottom.

- Or you can grant FaqCheck "Application permissions", which allows FaqCheck to access data from particular SharePoint folders whenever it needs to, allowing you to use a OneDrive spreadsheet as a "single source of truth" that FaqCheck will check for updates at regular intervals. However, enabling "Application permissions" requires approval from an administrator of your Microsoft products, such as your organization's IT department, and some additional configuration.

- FaqCheck needs to be configured with a client ID value and a tenant ID that it will use to identify itself to Microsoft. This client ID value shows on the main "App registration" page for "FaqCheck", listed under "Essentials > Application (client) ID" and "Tenant ID". Set these values as application secrets using `flyctl`:
  ```
  flyctl secrets set MICROSOFT_API_TENANT_ID=...
  flyctl secrets set MICROSOFT_API_CLIENT_ID=...
  flyctl secrets set MICROSOFT_API_PASSWORD=...
  ```
  where the `MICROSOFT_API_PASSWORD` is the client secret generated in the next step.

- For either delegated permissions or application permissions, FaqCheck will also need to configure a client secret. This is a secret value that the FaqCheck application will use like a password for signing in to access Microsoft resources. On the sidebar, under "Client secrets", click "New client secret". Add a description and click "Add". The new secret key and client ID values show up in the "Client secrets" table. You will need to copy the secret key now because this is the only time the whole value will be visible -- if this secret is lost then you will need to generate a new value. It should not be stored anywhere else, because if it is compromised it would allow an attacker to do any action FaqCheck can do with the API, such as read any of your files.

- TODO: configuring selected permissions for a particular SharePoint folder

### Adding a Microsoft Teams bot