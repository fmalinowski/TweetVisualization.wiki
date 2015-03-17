**MySQLAccessor**
Used to connect to the SQL database for the purpose of extracting tweets. Has the methods needed to query the db, but as described previously, this is only done once during startup in order to improve performance.

![](http://i.imgur.com/WJg0quw.png)

**FrontEndGraphBuilder**
This class is used to build the offline graph originally. This is done for the entire graph initially. In this case, with the ~230,000 Superbowl tweets pulled from the MIST Lab at UCSB. From here, queries can then be sent to the graph in order to generate smaller sampled subgraphs, rather than re-polling the SQL db, which can be quite slow.