# Configuration Properties

Metascope makes use of the [Typesafe Config Library](https://github.com/typesafehub/config) for configuration purposes. 

Hence, all configuration properties and their default values are defined in and taken from the file `reference.conf` on the classpath in the JSON-like HOCON format. 

Some properties may have to be overwritten. This can happen by
- editing the `application.conf` file in the metascope/config folder or
- setting the system property `-Dconfig.file` pointing to a conf file when launching the JVM.

At the very minimum, you should check and set if necessary:
- the Resource Manager, Namenode, and Metastore hosts (`metascope.hadoop.*`, `metascope.metastore.*`);
- the Kerberos Metastore principal (`metascope.kerberos.principal`);
- the Hive JDBC URL (`metascope.hiveserver2.url`)
- the Schedoscope instance (`metascope.schedoscope.*`)


# Repository configuration

Metascope uses a relational database as the main metadata repository and an [Apache Solr](http://lucene.apache.org/solr/) instance as an index for searching and filtering purposes. If Metascope is run in embedded mode (which is the default), it will create an embedded instance of [Apache Derby](https://db.apache.org/derby/) and a Solr index in the metascope folder:

* `metascope/repository/`: Local metadata repository (Derby instance)
* `metascope/solr/`: Local Solr index

In production, especially when you have a huge amount of tables and partitions, it is recommended to use a standalone database and Solr instance.

***

**External (Standalone) Metadata Repository**

Metascope uses Hibernate to communicate with the relational database, which means that most of the common relational databases should suit Metascope (check https://developer.jboss.org/wiki/SupportedDatabases2) 

Note: At the moment, only MySQL has been tested. Feel free to use other databases like Oracle or PostgreSQL.

Here is an example for a MySQL configuration:

    repository {
        url = "jdbc:mysql://localhost/anyDatabase?createDatabaseIfNotExist=true"
        user = "username"
        password = "secret"
        dialect = "org.hibernate.dialect.MySQL5Dialect"
    }

***

**External (Standalone) Metadata Index**

To use a standalone Solr server, set the `metascope.solr.url` in the `application.conf` file to `http://solrhost:solrport`. The Solr instance needs a core (the actual index) named `metascope` in which it persists the indexed data. At the moment, it is not possible to create a Solr core  on the fly.
Create a core named `metascope` with the appropriate [solrconfig.xml](/kaaas/Metascope/blob/master/src/main/resources/solr/metascope/conf/solrconfig.xml) and [schema.xml](/kaaas/Metascope/blob/master/src/main/resources/solr/metascope/conf/schema.xml)) files. For further information, check
[How do I create a Solr Core](https://www.codeenigma.com/host/faq/how-do-i-create-solr-core-my-server#solr4)

# Reference configuration

Here, you find the commented default configuration of Metascope's `reference.conf`. 

For an example of how to override these settings, you can also take a look at the [Quick Start Guide](Quick Start Guide).

    #
    # Schedoscope configuration properties and default values
    #

    metascope {

        #
        # Configure where your Schedoscope instance is running
        #

        schedoscope {

            #
            # Host where Schedoscope instance is running
            #

            host = "localhost"

            #
            # Port on which the Schedoscope web service listens for connections
            #

            port = 20698
        }

        #
        # Configure authentication method
        #
  
        auth {
  
            #
            # Possible methods = ["simple", "ldap"]
            # simple: custom user management
            # ldap: external ldap directory is used for authentication
            #
  	
            authentication = "simple"
  	
            #
            # ldap settings
            #
  	
            ldap {
  	  
                #
                # ldap server url
                #
  	  
                url = ""
  	  
                #
                # ldap manager dn
                #
  	  
                managerDn = ""
  	  
                #
                # ldap manager password
                #

                managerPassword = ""

                #
                # ldap user dn pattern
                #	

                userDnPattern = ""

                #
                # ldap group search base
                #

                groupSearchBase = ""

                #
                # Allowed groups to access Metascope
                #

                allowedGroups = "";

                #
                #	Admin group(s): User will have admin rights
                #
  	  
                adminGroups = "";
      
            }
  	
        }

        #
        # Settings related to core Hadoop
        #

        hadoop {

            #
            # Address and port of the HDFS namenode. Note that any locally configured Hadoop environment
            # takes precedence.
            #

            namenode = "hdfs://localhost:8020"
        }

        #
        # Kerberos-related settings
        #

        kerberos {

            #
            # The kerberos principal required for access to the Metastore
            # E.g.: hive/somemachine@SOMEDOMAIN.COM
            #

            principal = ""
        }

        #
        # Settings related to the Hive metastore
        #

        metastore {

            #
            # Thrift URI to metastore service
            #

            metastoreUri = "thrift://localhost:9083"
        }

        #
        # Settings related to the Hive server
        #

        hiveserver2 {

            #
            # Hive JDBC URL to connect to Hive Server 2
            #

            jdbcDriver = "org.apache.hive.jdbc.HiveDriver"

            #
            # Hive JDBC URL to use for issueing queries
            #

            url = "jdbc:hive2://localhost:10000/default"

            #
            # Hive user which executes the queries
            #

            user = ""

            #
            # Password of the defined user
            #

            password = ""
        }

        #
        # Database which is used as the metadata repository.
        # Default: embedded Apache Derby instance, which creates a local repository in the metascope directory ('.../metascope/repository')
        #

        repository {

            #
            # JDBC URL to database server
            #

            url = "jdbc:derby:{metascope.dir}/repository;create=true"

            #
            # database user
            #

            user = "sa"

            #
            # users password
            #

            password = ""

            #
            # Dialect to use to talk to database. For further information, visit:
            # http://docs.jboss.org/hibernate/orm/3.5/javadocs/org/hibernate/dialect/package-summary.html
            #

            dialect = "org.hibernate.dialect.DerbyTenSevenDialect"
        }

        #
        # Settigns relataed to the Apache Solr instance
        #

        solr {

            #
            # URL to Solr instance. 
            # Default: embedded Apache Solr instance, which creates a local index in the metascope directory ('.../metascope/solr')
            #

            url="{metascope.dir}/solr"
        }

        #
        # General settings concerning logging (via SLF4J) 
        #

        logging {

            #
            # Path to logfile
            #

            logfile = "{metascope.dir}/logs/metascope-service.log"

            #
            # Log level granularity
            #

            loglevel = "INFO"
        }

    }