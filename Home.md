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