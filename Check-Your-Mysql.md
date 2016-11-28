**### MySQLTuner is a tool written in Perl **

which helps you increase the performance of your MySQL database server. It is really easy to use and it is recommended to analyze your BlaBlaNet Social Network regularly in order to get the best performances.  


First of all, login to your server and perform a system upgrade. It may take a few minutes but it is crucial for your server’s security. Use the following command to upgrade all your system software to the latest version available:

`sudo apt-get update && sudo apt-get -y upgrade`

Once the upgrade is completed, you can proceed and install the MySQLTuner on your Ubuntu VPS. There are two easy ways to do that and we will cover both in this tutorial.

The first way is to use the apt package manager. It is a little easier and faster way to install MySQLTuner on your server than the other one mentioned above. Since MySQLTuner is already added to the Ubuntu repositories, you can install it using the following command:

`sudo apt-get install mysqltuner`

To run MySQLTuner, you can execute the command:

**sudo mysqltuner**

It could take a few moments before the MySQLTuner provides you with the final report.


As a result, you should get something like this:

 `**-------- Recommendations -----------------------------------------------------**`

 `**General recommendations:**`

     `**Run OPTIMIZE TABLE to defragment tables for better performance**`

     `**Reduce or eliminate unclosed connections and network issues**`

     `**When making adjustments, make tmp_table_size/max_heap_table_size equal**`

     `**Reduce your SELECT DISTINCT queries which have no LIMIT clause**`

 `**Variables to adjust:**`

     `**query_cache_type (=1)**`

     `**tmp_table_size (> 16M)**`

     `**max_heap_table_size (> 16M)**`