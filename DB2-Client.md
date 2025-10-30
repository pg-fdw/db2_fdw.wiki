### Introduction
It is assumed you have been able to source a legal copy of IBM DB2 Client. How to source that is not subject to this article.
By the time of writing this article Client v11.1.4fp7_linuxx64_client.tar, the client archive file, was used. The installation was done on Oracle Linux 8.

### Preparation
* download the client archive file to your home directory on your linux system.
* untar the archive file `tar xvf <filename>`

### Installation
* change to the client directory in your home directory after untaring the archive
* Locate the db2_install.sh script
* run `sudo ./db2_install.sh` and answer the subsequent questions with yes, as we did, or chose other answers that fit your situation better

You should be able to locate the client code in `/opt/ibm/db2/V11.1`, if you chose the default directory at installation.

### Configuration
* navigate to `/opt/ibm/db2/V11.1/instance`
* run command `sudo ./db2ictr -s client postgres`, which will create an instance in the user postgres home directory (/var/lib/pgsql)
You should be able to locate a folder /var/lib/pgsql/sqllib as well as a file /var/lib/pgsql/.profile, now.
* ensure .profile gets executed when logging on to user postgres, wich has been done by adding it to .bash_profile
When .profile gets executed it will establish the environment for the user postgres to use db2 command line utility

### Postgres enhancements
* to ensure postgres database engine is able to locate required shared object libraries and knows some crutial environment variables, we copied `/usr/lib/systemd/system/postgresql-xx.service` to `/etc/systemd/system` and modified it
* add the following lines to the `/etc/systemd/system/postgresql-xx.service` file

`
Environment=LD_LIBRARY_PATH=/usr/pgsql-xx/lib:/var/lib/pgsql/sqllib/lib64:/var/lib/pgsql/sqllib/lib64/gskit:/var/lib/pgsql/sqllib/lib32
Environment=DB2INSTANCE=postgres
Environment=DB2_HOME=/var/lib/pgsql/sqllib
Environment=DB2LIB=/var/lib/pgsql/sqllib/lib
Environment=PATH=/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/usr/pgsql-xx/bin:/var/lib/pgsql/sqllib/bin:/var/lib/pgsql/sqllib/adm:/var/lib/pgsql/sqllib/misc:/var/lib/pgsql/sqllib/gskit/bin
`

* do not forget to save the change and invoke `sudo systemctl daemon-reload` to activate those changes
With that when you start postgres the database will have access to db2 client shared object libraries and the clients environment, when it needs to load the db2_fdw shared object library later.

### DB2 preparations
While logged on to user postgres on your system, run these commands to prepare access to a remote DB2 database. In our case we used a DB2 V12.1 on Oracle Linux 8.

    db2 catalog tcpip node <nodename> host <ip or hostname> server <portnumber>
    db2 catalog database <dbname> at node <nodename>

For example

     db2 catalog tcpip node DB2 host db2.mydomain.org server 25010
     db2 catalog database SAMPLE at node DB2
    
Check your node by issuing `db2 list node directory` and the output should look like:

     Node Directory
     
     Number of entries in the directory = 1
     
     Node 1 entry:

      Node name                      = DB2
      Comment                        =
      Directory entry type           = LOCAL
      Protocol                       = TCPIP
      Hostname                       = db2.mydomain.org
      Service name                   = 25010
     

Check your database by issuing `db2 db directory`

     System Database Directory
    
     Number of entries in the directory = 1
    
     Database 1 entry:
     
      Database alias                       = SAMPLE 
      Database name                        = SAMPLE
      Node name                            = DB2
      Database release level               = 14.00
      Comment                              =
      Directory entry type                 = Remote
      Catalog database partition number    = -1
      Alternate server hostname            =
      Alternate server port number         =

Now connect to that database `db2 connect to sample user db2inst1 using db2inst1` and you should see

    db2 => connect to sample user db2inst1 using db2inst1
    
       Database Connection Information
    
     Database server        = DB2/LINUXX8664 12.1.1.0
     SQL authorization ID   = DB2INST1
     Local database alias   = SAMPLE

The system now is ready to use db2_fdw with postgres.
