## Entity-Relationship-Diagram


TurboVault4dbt allows users to visualize their Data Vault Model using DBDocs. Based on Your metadata, TurboVault4dbt is able to generate a .dbml file which is parsed to DBDocs to create an Entity-Relationship-Diagram of Your Data Vault model.
The diagram includes highlighting primary keys and references between entities as well as clustering the entities based on their group allocation.

This screenshot is an example of an Entity-Relationship-Diagram based on the Snowflake Sample Dataset. It is also publicly available on [ DBDocs Documentation](https://dbdocs.io/hle/TPCH_Data?view=relationships).
<img src="https://user-images.githubusercontent.com/78927659/236477590-5b78dcfc-dcdb-4f0e-afb1-b565a770e430.png" width="100%" height="100%">
[<i>view the screenshot</i>](https://user-images.githubusercontent.com/78927659/236477590-5b78dcfc-dcdb-4f0e-afb1-b565a770e430.png)


To use this feature, DBDocs needs to be installed and the user needs to be logged in.<br><br>
<b>Prerequisite</b>: Make sure NodeJS and NPM have been installed on your computer or local machine before the installation.
<br><br>
<b>1. Install dbdocs</b>
<br>Run the following command:<br>
<br>using <b>npm</b>:
```
npm install -g dbdocs
```
<br>or using <b>yarn</b>:
```
yarn global add dbdocs
```
<br>You can check if dbdocs has been successfully installed by executing the <b>dbdocs</b> command.
```
$ dbdocs
dbdocs ======

VERSION
  dbdocs/0.6.2 win32-x64 node-v12.16.1

USAGE
  $ dbdocs [COMMAND]
  
COMMANDS
  build     build docs
  help      display help for dbdocs
  login     login to dbdocs
  logout    logout
  ls        list projects
  password  set password for your project or remove password
  remove    remove docs
  token     generate or revoke your authentication token
  validate  validate docs content
```
<b>2. Login to dbdocs</b><br>
Before you can generate dbdocs views, you need to login by executing the following command (login via email)
```
$ dbdocs login
? Choose a login method: Email
? Your email: <your email address>
✔ Request email authentication
? Please input OTP code sent to the email:
```
By entering correctly the OTP code in the email, you will be able to access the dbdocs.

Check out the [official DBDocs Documentation](https://dbdocs.io/docs) for further information.