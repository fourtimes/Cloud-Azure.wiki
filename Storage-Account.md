### Storage Account in Cloud-Azure:-

> An Azure storage account contains all of your Azure Storage data objects: blobs, file shares, queues, tables, and disks. The storage account provides a unique namespace for your Azure Storage data that's accessible from anywhere in the world over HTTP or HTTPS. Data in your storage account is durable and highly available, secure, and massively scalable.

### Types of storage accounts:-
* Azure Storage offers several types of storage accounts. Each type supports different features and has its own pricing model. Consider these differences before you create a storage account to determine the type of account that's best for your applications.

|Type of storage account|Supported storage services|Redundancy options|Usage|
|-----------------------|--------------------------|-------------------|----|
|Standard general-purpose v2|Blob (including Data Lake Storage1), Queue, and Table storage, Azure Files|LRS/GRS/RA-GRS, ZRS/GZRS/RA-GZRS^2|Standard storage account type for blobs, file shares, queues, and tables. Recommended for most scenarios using Azure Storage. Note that if you want support for NFS file shares in Azure Files, use the premium file shares account type.|
|Premium block blobs3|Blob storage (including Data Lake Storage1)|LRS,ZRS^2|Premium storage account type for block blobs and append blobs. Recommended for scenarios with high transactions rates, or scenarios that use smaller objects or require consistently low storage latency.|
|Premium file shares3|Azure Files|LRS,ZRS^2|Premium storage account type for file shares only. Recommended for enterprise or high-performance scale applications. Use this account type if you want a storage account that supports both SMB and NFS file shares.|
|Premium page blobs3|Page blobs only|LRS|Premium storage account type for page blobs only.|
***
### Storage account endpoints:-
A storage account provides a unique namespace in Azure for your data. Every object that you store in Azure Storage has an address that includes your unique account name. The combination of the account name and the Azure Storage service endpoint forms the endpoints for your storage account.

When naming your storage account, keep these rules in mind:
* Storage account names must be between 3 and 24 characters in length and may contain numbers and lowercase letters only.
* Your storage account name must be unique within Azure. No two storage accounts can have the same name.

The following table lists the format of the endpoint for each of the Azure Storage services.
|Storage service|Endpoint|
|---------------|--------|
|Blob storage|`https://<storage-account>.blob.core.windows.net`|
|Data Lake Storage Gen2|`https://<storage-account>.dfs.core.windows.net`|
|Azure Files|`https://<storage-account>.file.core.windows.net`|
|Queue storage|`https://<storage-account>.queue.core.windows.net`|
|Table storage|`https://<storage-account>.table.core.windows.net`|
***
### Migrate a storage account:-
The following table summarizes and points to guidance on how to move, upgrade, or migrate a storage account:
|Migration scenario|Details|
|------------------|-------|
|Move a storage account to a **different subscription**|Azure Resource Manager provides options for moving a resource to a different subscription|
|Move a storage account to a **different resource group**|Azure Resource Manager provides options for moving a resource to a different resource group.|
|Move a storage account to a **different region**|To move a storage account, create a copy of your storage account in another region. Then, move your data to that account by using AzCopy, or another tool of your choice.|
|Upgrade to a general-purpose v2 storage account|You can upgrade a general-purpose v1 storage account or Blob storage account to a general-purpose v2 account. Note that this action cannot be undone.|
Migrate a classic storage account to **Azure Resource Manager**|The Azure Resource Manager deployment model is superior to the classic deployment model in terms of functionality, scalability, and security. For more information about migrating a classic storage account to Azure Resource Manager, see the "Migration of storage accounts" section of Platform-supported migration of IaaS resources from classic to Azure Resource Manager.|
***
### Transfer data into a storage account:-
*  Microsoft provides services and utilities for importing your data from on-premises storage devices or third-party cloud storage providers. Which solution you use depends on the quantity of data you're transferring.
***
### Storage account encryption:-
*  All data in your storage account is automatically encrypted on the service side.
***

Reference Documentation - https://docs.microsoft.com/en-us/azure/storage/common/storage-account-overview