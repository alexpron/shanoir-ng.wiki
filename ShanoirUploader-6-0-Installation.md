**Installation and migration notes, ShanoirUploader v6.0, 2019-08-08**

-----------------------------------------------------------------------------
A) If this is your first installation of ShUp, please follow the steps below:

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
B) If you have already an installation of ShUp, please follow the steps below
to migrate to the version v6.0:

- Stop all running instances of ShUp and be sure, that all started imports
have been finished.

- in the directory {user_dir}/.su/ DELETE the following files, if existing:
1) autoimport_server.properties
2) server.properties

You can delete the su.log, if you are sure there are no log infos left in it
still necessary. So you can start v6.0 with a clean log file.

Delete all files and folders in {user_dir}/.su/workFolder (containing past and ongoing imports),
but keep the workFolder. Please be sure before, that all important imports started have been
finished and send successfully to the server.

- Open the file shanoir_server.properties and save the following two lines
temporarily in a file of your choice:
shanoir.server.user.password=dc9f52b4a7ce782dc9a12b6v1e9d5349
shanoir.server.user.name=thor
Then delete the file shanoir_server.properties.

- in the folder {user_dir}/.su/ KEEP the following files, if existing:
1) dicom_server.properties (for not loosing your PACS configuration)
2) language.properties
3) proxy.properties (for not loosing your proxy settings)
4) shanoir_ng_server.properties (not used by v6.0 but keep for future)

- Start the new version v6.0 for the first time after having done the above.

- Verify, that after the startup a new file {user_dir}/.su/general.properties
and {user_dir}/.su/shanoir_server.properties have been created.

- Copy the two properties:
shanoir.server.user.password=dc9f52b4a7ce782dc9a12b6v1e9d5349
shanoir.server.user.name=thor
into shanoir_server.properties and replace the empty properties with the same
name in the file, to keep using your standard account after the migration.

For the OFSEP project some changes have to be applied:
- Change in general.properties and save the file
  1) mode.pseudonymus=true (to activate the usage of pseudonymus)
  2) mode.subject.common.name=auto-increment
- Copy the pseudonymus key into /.su/pseudonymus/.key in the format
key=key_value
- Change the URLs to the OFSEP server shanoir-ofsep.irisa.fr:
  1) shanoir_server.properties:
shanoir.server.uploader.service.url=https\://shanoir-ofsep.irisa.fr/Shanoir-Shanoir/ShanoirUploaderService?wsdl
  2) proxy.properties:
proxy.test.url=https://shanoir-ofsep.irisa.fr/Shanoir/login.seam