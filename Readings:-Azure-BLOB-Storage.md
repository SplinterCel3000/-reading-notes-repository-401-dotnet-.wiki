**What is Azuer Blob Storage?**
- Azure Blob storage is Microsoft's object storage solution for the cloud
- Blob storage is optimized for storing massive amounts of unstructured data

**About Blob Storage**
- Blob storage is designed for:

    - Serving images or documents directly to a browser.
    - Storing files for distributed access.
    - Streaming video and audio.
    - Writing to log files.
    - Storing data for backup and restore, disaster recovery, and archiving.
    - Storing data for analysis by an on-premises or Azure-hosted service.

**Blob storage resources**

- Blob storage offers three types of resources:

    - The storage account
          - A storage account provides a unique namespace in Azure for your data.
    - A container in the storage account
          - A container organizes a set of blobs, similar to a directory in a file system
    - A blob in a container
          - Block blobs store text and binary data, up to about 4.7 TB. Block blobs are made up of blocks of data that can be managed individually.
          - Append blobs are made up of blocks like block blobs, but are optimized for append operations. Append blobs are ideal for scenarios such as logging data from virtual machines.
          - Page blobs store random access files up to 8 TB in size. Page blobs store virtual hard drive (VHD) files and serve as disks for Azure virtual machines. For more information about page blobs, see Overview of Azure page blobs