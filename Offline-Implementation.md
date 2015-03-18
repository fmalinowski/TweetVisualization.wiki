**MySQLAccessor**
Used to connect to the SQL database for the purpose of extracting tweets. Has the methods needed to query the db, but as described previously, this is only done once during startup in order to improve performance.

**HashtagGraphBuilder**
This class is used to build the complete offline graph in memory based on the data extracted from the MySQL table tweets. This class is called before starting the web server. The purpose is to avoid querying the DB too often in order to provide faster responses to the clients requests. The HashtagGraphBuilder builds an instance of SortedHashtagGraph (subclass of HashtagGraph). The generated sortedHashtagGraph is used to generate smaller subgraphs upon requests coming from the users, rather than re-polling the SQL db, which can be quite slow.

The hashtags are the nodes of the graph. An edge exists between 2 hashtags when those two keywords are present in the same tweet. In addition, the nodes and edges are weighted according to their frequencies across all the tweets.
If a hashtag appears in a tweet and its node representation does not exist, it is be added to the graph. However if that node is already present in the graph, its weight will be incremented. The same behavior happens with the edges. If two hashtags appear together in the same tweet but there is no existence of an edge between them then that edge is added to the graph. However if the edge is already present in the graph, its weight is incremented. This is the role of the method *populateGraph* in the HashtagGraphBuilder class, which is called during the creation of the SortedHashtagGraph.

![](http://i62.tinypic.com/2cxtj89.png)

Once the SortedHashtagGraph object is completely generated, the sortGraph() method is called. This method sorts all the nodes and edges according to their popularity (weights of nodes and edges) so that a subset of this graph will be generated with only the most common nodes and edges.

**FrontEndGraphBuilder**
This class is used to build the offline graph originally. This is done for the entire graph initially. In this case, with the ~230,000 Superbowl tweets pulled from the MIST Lab at UCSB. From here, queries can then be sent to the graph in order to generate smaller sampled subgraphs, rather than re-polling the SQL db, which can be quite slow.

![](http://i.imgur.com/WJg0quw.png)