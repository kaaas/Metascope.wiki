# VM Quick Start Guide

As [already mentioned](Home), Metascope uses Schedoscope as the main source of metadata. To get started, follow the [Schedoscope Open Street Map Tutorial](https://github.com/ottogroup/schedoscope/wiki/Open-Street-Map-Tutorial).

From this point on, it is assumed that you have a running Cloudera Quickstart VM and a running Schedoscope instance.

1. Clone the Metascope git repository:

         [cloudera@quickstart ~]$ cd ~
         [cloudera@quickstart ~]$ git clone https://github.com/kaaas/metascope.git

2. Go into directory `metascope` and build the project:

         [cloudera@quickstart ~]$ cd ~/metascope
         [cloudera@quickstart metascope]$ mvn install

3. To configure Metascope for the Cloudera Quickstart VM, edit the application.conf file:

         [cloudera@quickstart metascope]$ gedit target/metascope/conf/application.conf

4. Set the following values:

         metascope.hadoop.namenode = "hdfs://quickstart.cloudera:8020"
         metascope.hiveserver2.user = "cloudera"
         metascope.hiveserver2.password = "cloudera"

5. Launch Metascope

         [cloudera@quickstart metascope]$ sh target/metascope/start-metascope.sh

Go to http://localhost:8080 and log in with

         username: admin
         password: admin

Check out the [User Guide](User Guide) to explore all features of Metascope