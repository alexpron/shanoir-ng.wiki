# **Installation and migration notes, ShanoirUploader v6.0.x, 2020-02-27**

-----------------------------------------------------------------------------
## A) If this is your first installation of ShUp (FIRST INSTALLATION)

, please follow the steps below:

- Download the .zip file and unzip it into the desired execution folder
- Start ShUp on using start-shup-linux-mac-java.sh for Linux and MacOS
- Start ShUp on using start-shup-windows-java.bat

During its first startup ShUp will create a configuration folder /.su/ in the
user's home directory and copy all default configuration files. Furthermore
ShUp will try to access to its default server https://shanoir.irisa.fr/Shanoir/login.seam.
If the connection can not be established he will propose you to enter proxy
settings to allow ShUp to connect to its server. If necessary, enter the settings
and continue.

For the OFSEP project some changes have to be applied:
- Change in general.properties and save the file
  1) mode.pseudonymus=true (to activate the usage of pseudonymus)
  2) mode.subject.common.name=auto-increment
- Copy the executables of /pseudonymus into /.su/pseudonymus
- On Linux/MacOS add execution flag to the corrsponding file (chmod)
- Copy the pseudonymus key into /.su/pseudonymus/.key in the format
key=key_value
- Change the URLs to the OFSEP server shanoir-ofsep.irisa.fr:
  1) shanoir_server.properties:
shanoir.server.uploader.service.url=https\://shanoir-ofsep.irisa.fr/Shanoir-Shanoir/ShanoirUploaderService?wsdl
  2) proxy.properties:
proxy.test.url=https://shanoir-ofsep.irisa.fr/Shanoir/login.seam

Now you can use the GUI of ShUp to configure your connection to the PACS or
configure your Shanoir account, or your language preference.

-----------------------------------------------------------------------------
## B) If you have already an installation of ShUp (MIGRATION, e.g. from v5.2)

, please follow the steps below to **migrate** to the version v6.0.x:

- **Stop** all running instances of ShUp (v5.2 or other) and be sure, that all started imports
have been finished. Verify that no instance of ShUp is currently running anymore (task manager).
- Delete the folder "workFolder" in **{user_dir}/.su/workFolder** (containing past and ongoing imports).
Please be sure before, that all important imports started have been finished and send successfully to the server.

- Start the new version v6.0.x for the first time.
Use **start-shup-linux-mac-java.sh** or **start-shup-windows-java.bat** from
the folder where you have copied the new version of ShUp.
- Verify, that the folder **{user_dir}/.su_v6.0.1/** has been created by ShUp.
- Verify, that after the startup a new file **{user_dir}/.su_v6.0.1/general.properties**
and **{user_dir}/.su_v6.0.1/shanoir_server.properties** have been created.

Starting from version v6.0.1 ShUp creates a new configuration folder for each version.
This allows running and testing multiple versions of ShUp on one machine without mixing the config.

- Now you can **stop ShUp v6.0.x** and migrate your existing configration from the previous version, e.g. v5.2:

- **Copy** the following files from the old version **{user_dir}/.su/** into **{user_dir}/.su_v6.0.1/**:
1) **dicom_server.properties** (for not loosing your PACS configuration)
2) **language.properties** (for not loosing your language configuration)
3) **proxy.properties** (for not loosing your proxy settings)

- Copy the two lines from the old version in **{user_dir}/.su/shanoir_server.properties**:
**shanoir.server.user.password=dc9f52b4a7ce782dc9a12b6v1e9d5349**
**shanoir.server.user.name=thor**
into **{user_dir}/.su_v6.0.1/shanoir_server.properties** and replace the empty properties
with the same name in the file, to keep using your standard account after the migration.

For the OFSEP project some changes have to be applied:
- Change in **{user_dir}/.su_v6.0.1/general.properties** and save the file
  1) **mode.pseudonymus=true** (to activate the usage of pseudonymus)
  2) **mode.subject.common.name=auto-increment**
- Copy folder of /pseudonymus into /.su_v6.0.x

- Make an import with the version v6.0.x and verify, that everything runs well.

- Delete the folder **{user_dir}/.su** to delete the configuration of the old versions.