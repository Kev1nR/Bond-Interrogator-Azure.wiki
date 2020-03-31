# The Bond Interrogator - Scene 2, Take 1: _The Azure set up_
<!-- TOC -->

- [The Bond Interrogator - Scene 2, Take 1: _The Azure set up_](#the-bond-interrogator---scene-2-take-1-the-azure-set-up)
  - [Hosting "The Bond Interrogator" on Azure](#hosting-%22the-bond-interrogator%22-on-azure)
    - [Creating an Azure account](#creating-an-azure-account)
    - [Configure Azure to host your site](#configure-azure-to-host-your-site)
  - [Moving your data to Azure](#moving-your-data-to-azure)
    - [Creating a Storage account](#creating-a-storage-account)
      - [Obtaining your account key data](#obtaining-your-account-key-data)
    - [Creating a Table Store](#creating-a-table-store)
      - [The Partition and Row keys](#the-partition-and-row-keys)
    - [Creating a Blob container](#creating-a-blob-container)

<!-- /TOC -->
Welcome back to the next stage of the Bond Interrogator SAFE-Stack tutorial. If you haven't seen the first part yet - and you'd like to - you can find it [here](https://github.com/Kev1nR/Bond-Interrogator-Azure/wiki).

> The complete code for this section is contained in **Scene2** of the Github repository. To clone the **Scene2** code issue the following comand in your git folder \
> _git clone --single-branch --branch Scene2 https://github.com/Kev1nR/Bond-Interrogator-Azure.git_

In this section we're going to perform two Azure related tasks: first we'll setup an Azure environment to allow us to host the website on Azure as an AppService, then we'll move our hard-coded Bond film data (currently a set of `BondFilm` records in the _Server.fs_ _/api/films_ route) up to an Azure Table repository, and similarly we'll add some character images and have those served up from an Azure Blob container.
For the standard free trial access go to the [Azure](https://azure.microsoft.com/) site and click the "Start for free" button and follow the prompts.


## Hosting "The Bond Interrogator" on Azure
[Azure](https://azure.microsoft.com) is a comprehensive cloud-based solution offering a very wide range of cloud computing services: application hosting, data analytics, data storage and Software as a Service (SaaS) to name a few.

### Creating an Azure account
If you don't already have an Azure account you can set one up for free which allows limited use of Azure services, but more than enough for this purpose.
**Note** the standard Free trial requires that you use a credit card, but _this will not be charged unless you remove the credit limit option_.
There are other methods to obtain free access which may be more suitable, or give you more options, e.g. if you have a developer MSDN license.The

For the standard free trial access go to the [Azure](https://azure.microsoft.com/) site and click the "Start for free" button and follow the prompts.

### Configure Azure to host your site
A lot of the configuration work is done for you in the SAFE stack setup when you chose the _--deploy azure_ option; however, you'll also need to do a fair amount of work within your Azure account to prepare it. Read through the [SAFE documentation - Deploy to App Service to get started](https://safe-stack.github.io/docs/template-appservice/).

**Note** I experienced a number of problems following these SAFE documentation instructions: the app wouldn't build and when I fixed that problem it wouldn't deploy. I describe those issues and fixes below.

__Problem 1 - won't build due to missing 'Tenant ID'__. The  instructions advise use of the following fake build command:

```f#
fake build --target appservice
     -e subscriptionId=<subId>
     -e clientId=<clientId>
     -e environment=<environment> (optional)
     -e location=<location> (optional)
     -e pricingTier=<pricingTier> (optional)
```

however, this resulted in an exception being thrown that made reference to a missing _tenant ID_. If you examine your recently created **app registration** on Azure you should see that a _tenant ID_ is listed, so take a copy of this to pass to the command above. You'll notice there is no _-e tenantId=<tenantId>_ option in the build command so, at this point, you'll need to edit the _build.fsx_ script to accept it.

Open _build.fsx_ and find the **ArmTemplate** target; there you'll see the environment handlers for `subscriptionId`, `clientId`, etc. Add the following to accept a _tenantId_:

```f#
let tenantId = try Environment.environVar "tenantId"
               |> Guid.Parse with _ ->
                      failwith "Invalid Tenant ID. This should be the Tenant ID of a Native application registered in Azure with permission to create resources in your subscription."
```
you'll also need to edit the `authenticateDevice` arguments a few lines down to change
```f#
|> authenticateDevice Trace.trace { ClientId = clientId; TenantId = Some tenantId }
```

To personalise your app a bit more also make the following changes:
_build.fsx_: change the `resourceGroupName` to
`let resourceGroupName = "bond-interrogator-" + environment`
and a little further down change ``DeploymentName = "SAFE-template-deploy"`` to `DeploymentName = "bond-interrogator"`.
_arm-template.json_: Locate the variables section and change "_safe_" to "_bond-interrogator_"

```js
"variables": {
        "environment": "[toLower(parameters('environment'))]",
        "prefix": "[concat('bond-interrogator-', variables('environment'))]",
        "appServicePlan": "[concat(variables('prefix'), '-web-host')]",
        "web": "[concat(variables('prefix'), '-web')]",
        "storage": "[concat('bi', variables('environment'), 'storage')]",
        "insights": "[concat(variables('prefix'), '-insights')]"
    },
```

> __ALERT \<start\>: ***************************__ \
At this point I fell down a deep rabbit hole from which I am only just emerging.
The _arm-template.json_ that gets automatically generated by the SAFE-stack template is configured to create a new data storage location each time you run the build - this is not what I was expecting, and it's taken me quite some time to puzzle out how to avoid it. I'm still far from clear about how this all works, but I do at least have the expected results of setting a known connection string for my Azure deployed website. \
**Make the following changes**:
_arm-template.json_ -
               to the parameters section add two new parameters \
__ALERT \<end\>: *****************************__

```js
"storageaccountname": {
    "type": "string"
},
"storageaccountkey": {
    "type": "string"
}
```
from the variables section remove the existing "storage" variable and add
```js
"storagename": "[toLower(parameters('storageaccountname'))]",
"storagekey": "[parameters('storageaccountkey')]",
```
remove the whole _Microsoft.Storage.storageAccounts_ resource block and the _dependsOn resourceId_ block towards the end of the template file.
finally replace the _STORAGE_CONNECTION_STRING_ appSetting with the following:

```js
name": "CONNECT_STR",
         "value": "[concat('DefaultEndpointsProtocol=https;AccountName=',
                    variables('storagename'), ';AccountKey=', variables('storagekey'),
                    ';EndpointSuffix=core.windows.net')]"
```

Those new parameter keys need to be reflected in your _**build.fsx**_ script, so find the _ArmTemplate_ target and just below _resourceGroupName_ add

```js
let storageaccountname = Environment.environVarOrDefault "storageaccountname" ""
let storageaccountkey = Environment.environVarOrDefault "storageaccountkey" ""
```

After editing the _arm-template.json_ and _build.fsx_ the fake command to deploy your site is:The

```js
fake build --target appservice
     -e subscriptionId=<subId>
     -e clientId=<clientId>
     -e storageaccountname=<storageAccountName>
     -e storageaccountkey=<storageAccountKey>
     -e environment=<environment> (optional)
     -e location=<location> (optional)
     -e pricingTier=<pricingTier> (optional)
```

## Moving your data to Azure
To migrate the currently hardcoded Bond film data to Azure you'll need an Azure account - a free option is available to experiment with. For Bond film data storage I'll be making use of the [Table storage](https://azure.microsoft.com/en-us/services/storage/tables/) and [Blob container](https://azure.microsoft.com/en-us/services/storage/blobs/) services of Azure to store NoSQL style document data and media (mainly images) respectively.

_**Note** you can of course store your data elsewhere: static file, some other NoSQL store, some relational store._

**Note** [Azure storage is pretty cheap](https://azure.microsoft.com/en-us/pricing/details/storage/blobs/); e.g. Block Blob storage is currently < £0.02 per GB/month with other similarly small charges per 10,000 Read/Write operations.

### Creating a Storage account
<table>
<tr>
<td>Login to your <a href="https://portal.azure.com/">Azure portal</a> and you'll see a <strong>Create a resource</strong> menu option in the left navigation bar.  Click this and scroll down to the <strong>Storage</strong> item to view the <strong>Storage account</strong> option.</td>
<td>

![Create Azure resource](images/Azure_create_resource.png)

</td>
</tr>
<tr>
<td>At this point I would recommend clicking the <strong>Quickstart</strong> tutorial which will guide you through the setup of your storage account - just accept the defaults, you'll need to create a new <strong>Resource group</strong> if you don't have one already.</td>
<td>

![Create an Azure storage account](images/Azure_create_stroage_account&#32;1.png)

</td>
</tr>
</table>

#### Obtaining your account key data
Once your storage account is created you can get access to your _account key_ and _connection string_. From your **Storage account** click on the _Access keys_ menu option to view the keys and connection strings that Azure has generated for you.
**Note** you can refresh these at any time if you believe they may have been compromised.

![Azure storage account keys](images/Storage&#32;account&#32;keys.png)

### Creating a Table Store

I'm going to use the Azure Table service to created data stores for the Bond film data. These tables are unstructured "NoSQL" type stores. For this section we'll create three stores **BondFilm** (general film data including the main characters), **TheEnemy** (a list of foes, indexed by film) and **TheGirls** (a list of Bond girls, again indexed by film).
<table>
<tr>
<td>1.</td>
<td>Select your StorageAccount then scroll down the options list to the Table service option.</td>
<td rowspan=3>

![Creating tables](images/CreateTables.png)

</td>
</tr>
<tr>
<td>2.</td>
<td>Click on Tables</td>
</tr>
<tr>
<td>3.</td>
<td>Click the blue '+' to add a new table</td>
</tr>
</table>

The BondFilm table is structured as follows:
<br/>&nbsp;&nbsp;_SequenceId_ integer
<br/>&nbsp;&nbsp;_Title_ string
<br/>&nbsp;&nbsp;_Synopsis_ string
<br/>&nbsp;&nbsp;_Bond_ string
<br/>&nbsp;&nbsp;_M_ string
<br/>&nbsp;&nbsp;_Q_ string

So, for example, the first row in that table looks like this

![The Bond film table](images/Bondfilm&#32;table.png)

Similarly create tables for TheEnemy and TheGirls. Both these tables are character information tables and have the same structure e.g.

![The character info table](images/CharacterInfo&#32;table.png)

#### The Partition and Row keys

The combination of _PartitionKey_ and _RowKey _provide unique access to each row in your table. Use _PartitionKey _as a grouping entity e.g. in the character info tables I'm setting it to the film sequence Id; the _RowKey _then identifies a row within the table (character name). The _Timestamp _is auto generated by Azure whenever you edit the row.

### Creating a Blob container

As you'd expect **Blob containers** are for storing **Blobs** (binary large objects) such as whole documents, music, video and images. Blob data is unstructured and you just upload each media item into an appropriately named container; however, you can add a virtual folder structure by including '/' in your blob name.

1. From your storage account option locate the **Blob service** option.
2. Click **Containers**
3. Add a new container called **bond-film-media**.

> The source code folder _src/Client/public_ contains some images for use within page components of the **Bond Interrogator** app. These will be uploaded to the Azure **bond-film-media** container.

4. To create a Blob media item -
    1. click the _Upload _option,
    2. select a file from your local filesystem,
    3. Before you click the **Upload** button click on the _Advanced_ dropdown and type the film's _Sequence id_ into the "Upload to folder" text box (e.g. Dr. No = 1, From Russia with Love = 2, ...); this will add some structure to the **bond-film-media** container by segregating the media items according to the film id.
    4. Click upload and wait for the upload to complete.
5. Now we have a number of images uploaded we can reference them in the website; however, at the moment they have long, and possibly unintuitive, URLs like **`https://?????storageaccount.blob.core.windows.net/bond-film-media/1/dr. no bond.jpg`**, but what we'd like is some means to reference each media item in a consistent way and for this we can make use of _metadata_.

<table>
<tr>
<td>Click on a media blob item to open its property page then scroll to the bottom until you see the empty <i>Metadata</i> collection. Metadata is configurable in any way you like and, for these character images, we'll use a combination of <i>SequenceId</i> and <i>Character</i> name to form a key into each image. The metadata can be anything you want but the aim here is just to make all blob items consistently accessible so we'll use this combination for each of the character images.</td>
<td rowspan=2>

![Image metadata](images/ImageMetadata.png)

</td>
</tr>
<td><strong>Note</strong> for a quick start guide to using Azure blob containers see <a href="https://docs.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal">here</a>. Specifically for consideration around <i>Blob container</i> naming conventions see <a href="https://docs.microsoft.com/en-gb/rest/api/storageservices/naming-and-referencing-containers--blobs--and-metadata">here</a>.</td>
<tr></tr>
</table>

That's all for this section, next we'll look at the code to pull data from Azure for inclusion in the app.