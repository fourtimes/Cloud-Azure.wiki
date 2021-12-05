* A storage account provides a unique namespace in Azure for your data. Every object that you store in Azure Storage has an address that includes your unique account name. The combination of the account name and the Azure Storage service endpoint forms the endpoints for your storage account.

When naming your storage account, keep these rules in mind:
1. Storage account names must be between 3 and 24 characters in length and may contain numbers and lowercase letters only.
2. Your storage account name must be unique within Azure. No two storage accounts can have the same name.

The following table lists the format of the endpoint for each of the Azure Storage services.
|Storage service|Endpoint|
|---------------|--------|
|Blob storage|`https://<storage-account>.blob.core.windows.net`|
|Data Lake Storage Gen2|`https://<storage-account>.dfs.core.windows.net`|
|Azure Files|`https://<storage-account>.file.core.windows.net`|
|Queue storage|`https://<storage-account>.queue.core.windows.net`|
|Table storage|`https://<storage-account>.table.core.windows.net`|
