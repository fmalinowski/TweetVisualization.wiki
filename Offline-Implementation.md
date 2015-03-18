**MySQLAccessor**
Used to connect to the SQL database for the purpose of extracting tweets. Has the methods needed to query the db, but as described previously, this is only done once during startup in order to improve performance.

**HashtagGraphBuilder**
This class is used to build the complete offline graph in memory based on the data extracted from the tweets MySQL table. This class is called before starting the web server. The purpose is to avoid querying the DB too often in order to provide faster responses to the clients requests. The HashtagGraphBuilder builds an instance of SortedHashtagGraph (subclass of HashtagGraph). The generated sortedHashtagGraph is used to to generate smaller subgraphs upon requests coming from the users, rather than re-polling the SQL db, which can be quite slow.

Once the SortedHashtagGraph object is completely generated, the sortGraph() method is called. This method sorts all the nodes and edges according to their popularity (weights of nodes and edges) so that a subset of this graph will be generated with only the most common nodes and edges.

![](http://i.imgur.com/WJg0quw.png)

**FrontEndGraphBuilder**
This class is used to build the offline graph originally. This is done for the entire graph initially. In this case, with the ~230,000 Superbowl tweets pulled from the MIST Lab at UCSB. From here, queries can then be sent to the graph in order to generate smaller sampled subgraphs, rather than re-polling the SQL db, which can be quite slow.