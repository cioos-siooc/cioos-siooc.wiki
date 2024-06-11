In general, the process to upgrade a ckan instance is to
1. Pull the latest changes the cioos-siooc/ckan repo to your server
2. Pull down the latest cioos/ckan docker image release
3. Delete existing ckan home volume and recreate ckan containers

For specific requirements for each release you should check the release notes at https://github.com/cioos-siooc/ckan/tree/cioos/contrib/docker/release_notes
