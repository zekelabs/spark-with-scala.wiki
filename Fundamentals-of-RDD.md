###Introduction
* RDD - Resilient Distributed Dataset
* Represents distributed dataset

###Ways of RDD creation
* From TextFile - reading a large file,database
* From Collections - loading scala collection, used only for learning purpose.
 
###Creation of RDD from textFiles
* sc.textFile(path)

##RDD Operations
###Transformations
* Operations which create new RDD
* They are operated lazily, only when actions are used with them.

###Action
* Creates non RDD object ( number, Array, List, Map ) out of RDD.
* Only on finding an action, the transformation executes to result.


