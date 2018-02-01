### Compilation command
* build-shanoir-ng [MS_NAME]
  * Create image from maven projet of ShanoirNG repository

### Container management commands
* dk start [CONTAINER_NAME]
  * Start container with new image
* dk stop [CONTAINER_NAME]
  * Stop container with new image
* dk restart [CONTAINER_NAME]
  * Restart container with new image
* dk init [CONTAINER_NAME]
  * Initialize container with script **container_init**
* dk migrate [CONTAINER_NAME]
  * Migrate container with script **container_migrate**
  * Each container has a version. Migration is done version by version
* dk purge [CONTAINER_NAME]
  * Purge container data
* reset-qualif-shanoir
  * Reset all qualif microservices with production data

More informations about docker management could be found on old Shanoir wiki: http://shanoir.gforge.inria.fr/doku.php?id=intern:docker:dev

### Container files management
Scripts should have execute mode. You can add this mode to files with this command:
* git update-index --chmod=+x [FILE]