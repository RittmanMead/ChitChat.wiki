This guide shows you how to install ChitChat. It will require you to have administrator access to OBIEE as well as access to the physical machine on which the server resides. When you download the installer, the installation directory should not be modified at all. For convenience, move the directory to a convenient access location, such as a home directory or the desktop.

# Installation

## Database Setup

The installer has the ability to build the database tables required, without specifying a new username. If the correct permissions are provided, the installer will create a new user `RMREP`, and create tables required for the application to operate correctly. The SQL scripts being executed can be found in the `SQLScripts` directory in the default installation directory. Please feel free to read those files (the installer replaces placeholders at runtime, so some syntax may not make perfect sense). For Oracle 12c databases, identify a pluggable database for the application to install to (The SID should be preceded by a `/`, rather than a `:` in the JDBC Connection String).

Go to the location of `SocializeInstaller.jar`, and execute the following command:

```
java -jar SocializeInstaller.jar -Method:BuildDatabase -DatabasePath:/app/oracle/oradata/ORCL/ -JDBC:"jdbc:oracle:thin:@localhost:1521:ORCL" -DatabaseUser:”sys as sysdba” -DatabasePassword:password -NewDBUserPassword:password1
```

The above command requires the following parameters:
* `-Method` - Tells the installer what process in the installation you wish to carry out, followed by a colon and the process name. In this case, building the database (`buildDatabase`).
* `-DatabasePath` - Tells the installer where to place the datafiles for ChitChat in your database server.
* `-JDBC` - Tells the installer what JDBC driver to use, followed by a colon and then the JDBC string.
* `-DatabaseUser` - Specifies the user to access the database with and create the tables required by ChitChat.
* `-DatabasePassword` - Specifies the password for the user previously given.
* `-NewDBUserPassword` - Indicates the password for the new database user (`RMREP`) being created.

