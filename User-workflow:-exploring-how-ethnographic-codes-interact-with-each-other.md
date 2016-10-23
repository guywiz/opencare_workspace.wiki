
This page describes the user journey of an ethnographer.  After doing the coding in part or completely, she takes an overall look at the data. 
1. Use the data to build a **codes co-occurrence graph**. Nodes are ethnographic codes: edges are co-occurrences. Two codes are connected if they co-occur in the same post or comment.
2. In opencare-scale studies, the codes co-occurrence graph will be large and densely connected, hence unreadable. We reduce it, keeping only edges that satisfy the following condition: the two codes co-occur at least _k > 1_ times. Our sample data (about 20% of the projected opencare study) induced a codes co-occurrence graph with 300 nodes and 

    e(i,j) >= k > 1 
