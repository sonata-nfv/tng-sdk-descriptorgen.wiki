![tango_logo](https://raw.githubusercontent.com/wiki/sonata-nfv/tng-api-gtw/images/sonata-5gtango-logo-500px.png)

Welcome to the `tng-sdk-descriptorgen` wiki. This descriptor generator can automatically generate virtual network function descriptors (VNFDs) and network function descriptors (NSD) based on high-level information provided through a simple GUI.

## Example

To test the descriptor generator directly, without download or installation, go to https://sonata-nfv.github.io/tng-sdk-descriptorgen/.
Enter some high-level information about the network service you want to create, e.g., by adding multiple VNFs and specifying their images. Then click "Generate" to generate the corresponding VNFDs and NSD. The descriptor generator automatically generates descriptors for both *5GTANGO and OSM*. You can review and edit the descriptors on the following page. Once satisfied with the descriptors, click "Download all" to download the zipped descriptors. This automatically generates a project manifest (`project.yml`), which references all created descriptors and turns the downloaded descriptor directory in a NFV project. This project can then be read and further processed by tools like [`tng-sdk-project`](https://github.com/sonata-nfv/tng-sdk-project) or [`tng-sdk-package`](https://github.com/sonata-nfv/tng-sdk-package).