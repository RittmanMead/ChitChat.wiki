This guide shows you how to install ChitChat. It will require you to have administrator access to OBIEE as well as access to the physical machine on which the server resides. When you download the installer, the installation directory should not be modified at all. For convenience, move the directory to a convenient access location, such as a home directory or the desktop.

# Installation

## Database Setup

The installer has the ability to build the database tables required, without specifying a new username. If the correct permissions are provided, the installer will create a new user `RMREP`, and create tables required for the application to operate correctly. The SQL scripts being executed can be found in the `SQLScripts` directory in the default installation directory. Please feel free to read those files (the installer replaces placeholders at runtime, so some syntax may not make perfect sense). For Oracle 12c databases, identify a pluggable database for the application to install to (The SID should be preceded by a `/`, rather than a `:` in the JDBC Connection String).

Go to the location of `SocializeInstaller.jar`, and execute the following command:
```
java -jar SocializeInstaller.jar -Method:BuildDatabase -DatabasePath:/app/oracle/oradata/ORCL/ -JDBC:"jdbc:oracle:thin:@localhost:1521:ORCL" -DatabaseUser:”sys as sysdba” -DatabasePassword:password -NewDBUserPassword:password1
```
The above command