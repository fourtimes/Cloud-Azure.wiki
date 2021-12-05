### Storage Account in Cloud-Azure:-

> An Azure storage account contains all of your Azure Storage data objects: blobs, file shares, queues, tables, and disks. The storage account provides a unique namespace for your Azure Storage data that's accessible from anywhere in the world over HTTP or HTTPS. Data in your storage account is durable and highly available, secure, and massively scalable.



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