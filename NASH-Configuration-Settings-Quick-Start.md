In order to use NASH for video analysis you must configure the application by creating Azure Storage for analyzed videos, creating and connecting to a Databricks cluster for analysis jobs, and then set up Azure Active Directory to manage user access.

The configuration parameters can be accessed via the **gear icon**

![Gear Icon](https://www.dropbox.com/s/khitk7y417vfng3/settings-icon.png?raw=1)

and managed via the **Settings window**

![Settings](https://www.dropbox.com/s/xgkiis5e9tcu2hy/quick-start-configuration.png?raw=1)

## Step 1: Create Azure Storage and configure Storage Settings in NASH

### Create
Sign into your Azure Portal account and create a new general-purpose **Storage Account**

![create storage account](https://www.dropbox.com/s/xlledz2pmzxyl3t/storage1.png?raw=1)

Fill out a new storage account form
1. Select the **Subscription** in which to create the storage account
2. Select or create a new **Resource Group**
3. Enter a name for your storage account
4. Select the **Location**
5. For remaining fields keep the default options

To finalize the creation of your storage account select **Review & Create**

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
1. > a. Select Subscription
1. > b. Select an existing Resource Group or create a new one
1. > c. Enter a name for your Azure DataBricks Workspace
1. > d. Select Location that is as close to business locations as possible
1. > e. Click Review & Create
1. > f. Click Create to finalize the creation of the Azure Databricks service






