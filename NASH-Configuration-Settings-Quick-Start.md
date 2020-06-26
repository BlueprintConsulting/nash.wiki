In order to use NASH for video analysis you must configure the application by:
* Creating an Azure Storage for analyzed videos
* Creating and connecting to a Databricks cluster for video processing and analysis jobs
* Setting up Azure Active Directory to manage user access

The configuration parameters can be accessed via the **gear icon** in NASH

![Gear Icon](https://www.dropbox.com/s/khitk7y417vfng3/settings-icon.png?raw=1)

and managed via the **Settings window** in NASH

![Settings](https://www.dropbox.com/s/xgkiis5e9tcu2hy/quick-start-configuration.png?raw=1)



## Step 1: Create Azure Storage and configure Storage Settings in NASH

### Create
1. Sign into your Azure Portal account and create a new general-purpose **Storage Account**

![create storage account](https://www.dropbox.com/s/xlledz2pmzxyl3t/storage1.png?raw=1)

2. Fill out a new storage account form
> * Select the **Subscription** in which to create the storage account
> * Select or create a new **Resource Group**
> * Enter a name for your storage account
> * Select the **Location**
> * For remaining fields keep the default options

3. To finalize the creation of your storage account select **Review & Create**

![Review & Create](https://www.dropbox.com/s/wtmy6vp6bxfwj70/storage2.png?raw=1)

### Security
To ensure a secure method for domain sharing within NASH you must configure **Cross-origin Resource Sharing** (CORS).
For more information about [CORS](https://www.youtube.com/watch?v=evETAgJ7CIo) check out this video tutuorial.

1. In your Azure Portal, open the Created Storage Account page and navigate to CORS
2. Create a rule for a GET method - The asterisk wild-card **Allowed Origin** permits scripts hosted on any site to load your resources; listing a specific <base URI> will permit scripts hosted only on the specified site to load your resources.

![CORS](https://www.dropbox.com/s/4damqmpichbugby/storage3.png?raw=1)

Access Key management is also necessary for a securely configured instance of NASH.
1. Navigate to the **Access Keys** page for your particular storage account
2. Copy the account name and paste to the **Storage Name** field in NASH settings window
3. Copy the key value and paste to the **API Key** field in NASH settings window

![API Key](https://www.dropbox.com/s/gx8kp1r1620lsrv/storage4.png?raw=1)



## Step 2: Create Azure Databricks Connection and configure Databricks Settings

Azure Databricks allows for efficient video processing within NASH.


1. Sign into your Azure Portal account and create a new Azure Databricks service

![Create Databricks](https://www.dropbox.com/s/1ep5ix4hd8g5jln/databricks1.png?raw=1)

2. Once created fill out a new Azure Databricks form
> * Select Subscription
> * Select an existing Resource Group or create a new one
> * Enter a name for your Azure DataBricks Workspace
> * Select Location that is as close to business locations as possible
> * Click Review & Create
> * Click Create to finalize the creation of the Azure Databricks service

3. In the new Azure Databricks service, copy URL field and paste into Databricks URL field in NASH Settings window.

![Databricks URL](https://www.dropbox.com/s/5gu4fa145x0k9x2/databricks2.png?raw=1)

4. Click **Launch Workspace** to launch the Databricks portal

![Launch Workspace](https://www.dropbox.com/s/zh7xo86m2dpwjkf/databricks2.5.png?raw=1)

5. Within Azure Databricks portal, go to **Admin Console** and enable Container Services if disabled.

![Launch Workspace](https://www.dropbox.com/s/31bh5vm8ywazucv/databricks3.png?raw=1)

6. Within the Azure Databricks portal, navigate to **Clusters ** menu uption and select **New Cluster** and accept all of the default options except for:
> * Enter a specific name for your cluster
> * Select **Databricks Runtime Version 6.4** (_This is Critical_)
> * Select the **Terminate After __ minutes of inactivity** checkbox and provide a duration in minutes to terminate the cluster when the cluster is not being used.

7. In the NASH Databricks Settings Window, enter **Port 15001**.
* The current port identifier can be found in the _Dataricks Connection_ documentation. View [this](https://docs.databricks.com/dev-tools/databricks-connect.html)page for additional information.

![Port](https://www.dropbox.com/s/k5qqp3zbbe0ccwf/databricks4.png?raw=1)

8. Within the Azure Databricks Portal open the created **Cluster**. The URL for this specific page contains the **Org ID** and **Cluster ID** that need to be entered into the Databricks Settings Window in NASH.
> * **Org ID **is everything between the '_=_' and '_#_'
> * **Cluster ID **is everything betwee '_clusters/_' and '_configurations_'

![IDs](https://www.dropbox.com/s/zth0xa5mnzr8ft1/databricks5.png?raw=1)

9. Generate an **Access Token** in the Azure Databricks Portal. View [this](https://docs.databricks.com/dev-tools/api/latest/authentication.html#generate-a-personal-access-token)article for additional information on Access Token generation.
> * Copy the generated token and store in a secure location
> * Past token to the API token filed in the Databricks Settings Window in NASH.


## Step 3: Setting up Azure Active Directory Single Sign On
1. Register an application with Azure AD (portal.azure.com)
* Go to App Registrations and click “+New registration”
* Define Name and specify who has access to the application. Setting access to internal vs outside users 
* After setting up the registration information. The user will need the Application (client) ID and Directory (tenant) IDs from the app registration Overview details.
2. Nash Settings Configuration
* Go into the Nash application (add URL here) and click the gear to configure settings.
* Once IDs from previous step have been created add them into the Azure AD inputs on the Settings UI in the Nash application.
* The user will have to update the Directory ID, Application ID and Client Secret
3. Authentication Settings (in Azure portal)
* This is important since this enables the webflow throughout the Nash application
* The Redirect URI will be needed.
> * Use the Nash URL and add “login/oauth2/code/azure” to create the Redirect URI
> * A logout URL is also required. Take same Nash URL and add “/nash/providerLogout”
* Enable access tokens and ID tokens
* Set access for within or without the subscriptions
> * Nash does not support interactive flows so keep set to “No”
* Certificates and Secrets
> * Once new client secret is created have the ID stored in the Settings configurations in Nash application.
* API Permissions
> * Keep at default permissions is ok
* Owners
> * Confirm right personnel for usage of the application
* Login as Admin in Nash – just for me and Olga?
> * After deployment of Nash application and AD subscription, the user will have to login as a Admin.





