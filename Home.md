# OpenEM Uploader

This repository provides the components and deployment code for ScopeM OpenEM data uploader. 


## Workflows


### Image Acquisition and Upload
Images are acquired onto an SSD raid that is mounted as a network drive onto the camera computer (CC) and the support computer (SC). The CC does not allow additional software to be installed and is together with the microscope computer (MC) segregated into its own network. From the SC, the acquired image data (hundreds of images around 100MB in size) will be uploaded onto the _OpenEM Uploader_ service and registered with SciCat through a Web UI. The user authenticates using their ETH credentials. Necessary metadata (tbd) needs to be added before the upload/registration. The user gets notified (email, webpage?) once the upload has finished (tbc).

### Archiving
The archiving of the uploaded data can be triggered from SciCat's data catalog and integrates seamlessly into their workflow.

### Retrieval
The retrieval of the archived data can be triggered from SciCat's data catalog and integrates seamlessly into their workflow.

## Deployments
### Development
The latest development instance of the current service can be found at http://openem-dev.ethz.ch this is a development instance that can break at any time.

### Staging
In due time, a staging deployment shall be created that provides a more stable running instance of the code in this repo.

### Production
In due time, a production deployment shall be created.

# Features

| Label  | Description |
| ------ | ------ |
|   ReliableUpload     |  As a ScopeM user, I want to upload the acquired image stack through a web UI to an intermediate storage in order for the data to be archived. This should happen in a reliable fashion such that interruptions, pausing and resuming, and retrying are handled. The uploaded data should be verified. After completion, I want to be notified via email (?)|
|   Archiving/Retrieval    |  As a SciCat user, I want to archive ScopeM data on the ETH LTS and retrieve archived data from the ETH LTS through SciCat. I want this to be a transparent experience independent of the concrete LTS backend. |
| SciCatIntegration | As a ScopeM user, I want my uploaded data to be registered in SciCat in order to have it available through that interface. I want to be able to add and edit the required and necessary metadata. |
| Authentication | As a ScopeM user, I want to upload, archive and retrieve my data by authenticate myself using my ETH domain credentials. |