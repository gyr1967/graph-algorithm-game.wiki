15/11/2023 Email/Async Video Correspondence 

### Progress from last week

* Implementation of visualisation of BFS, needs polished

### Issues, solutions discussed 
#### Taken word-for-word from email

* Variables could be changed to current vertex

* The "v" under Variables is very confusing (I was looking for "v" in the graph image but then later realised you were using it for visited) and not really descriptive.. maybe delete it completely. How about you change Variables to Current vertex

* When you are currently on a vertex, could you make the vertex colour different from the colour of the visited vertices. Essentially, using different colours to represent different states

* As you are checking new neighbouring vertices and adding them to the queue, could you change the state of those vertices or highlight the edges adjacent to them (maybe make them bolder or thinner or lighter than the rest).
* Towards the end when you restarted the visualisation more slowly, on vertex B, you said A has been visited, so it's not being added again, but if you first highlighted all neighbours and then cancel out visited vertices by changing the state and then adding the rest to the queue, then it should be a bit clearer to people who are don't know much about algorithms at all.

### Actions for next week

* Continue working on implementation
* Make visualisation more visually appealing and clear
