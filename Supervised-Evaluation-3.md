### Background info
* Mechanical Engineering Student (4th year)
* Has minimal coding experience - one semester of python
* No foundational knowledge of data structures and algorithms

### The Evaluation Notes
* Participant (P) gave lots of feedback as they found issues - will note inline
* P read drop-down explanations, tried out the confetti example
* Tried the while-loop example - not clear as it fully evaluates in one, would be best to stagger it like in the game pages
* P couldn't easily identify the variable x as the number in the box for the confetti example - putting an x there would help
* P couldn't tell the separation between the pseudocode examples, would prefer some obvious separation, e.g. colours or a line etc
* Homepage wasn't clear - the 'What algs' section looks like they are external links. 
* Not clear how to get to the main big part of the game - a bigger button that leads to game would be ideal
* --
* P moved on to the game section
* P did not know what a vertex is - it is not explained anywhere on the page
* P read the pseudocode for BFS before beginning
* P found it confusing to figure out where to begin in BFS Visualisation
* P did not know what a queue is - it is explained on the homepage, but is forgotten by the time the knowledge would be useful
* P took their time making sure they understood what was happening in BFS Vis
* P found the language used in the pseudocode confusing - did not understand 'remove x from the queue' being the step before 'make x the current vertex'. Prefers movement-oriented language like 'move x from the queue to current vertex'
* Tried a few different graphs for BFS Vis
* P found the game pages cluttered. Did not like all the info being available at once and found it a lot to parse at one time. Would prefer information was shown as and when needed.
* --
* P moved on to BFS DIY
* P really struggled on starting BFS DIY. They kept hitting start or reset, and trying to use the drop-downs to control the graph.
* P did get the hang of controlling DIY
* P neglected to look at the current step, or follow the pseudocode to see what was the next step, and pressed a button assuming it was the right one
* Hiding the highlighting of the current step helped P force themself to follow and learn the pseudocode
* --
* P moved on to Dijkstra's (DFS skipped due to similar nature and time was running out on an obligation P had)
* P didn't remember what Dijkstra's algorithm is from the homepage description - having explanations on the game pages themselves would be good
* Skipping over the 'if' and 'while' condition highlighting was jarring and removed the continuity of following along for P
* P skimmed through Dijkstra's quickly - not gaining a full understanding of the inner workings, but trying for a general overview of what is happening
* P was unsure of what the edge-weight numbers meant
* It is not clear that the closest v can include the source itself!
* P not clear on the meaning of priority queue - how is this different from a queue?
* Needed lots of help completing Dijkstra's
* P did not find it clear that distance refers to the distance from vertex to source

### Feedback from participant
* Dijkstra's is not beginner friendly at all
* Previous step button could be helpful
* Pseudocode not clear in 'set distance to distance etc', would like a colon
* Need clear definitions of Dijkstra concepts on the page
* Show the addition when updating edge-weights so it is clear what operation is being carried out, or in other words, where the new number is coming from
* The terminology is obvious to a computer scientist, but not someone who has not encountered these things before.
* *_Is the website clear? No. P says it is trying to be too concise by keeping explanations/pseudocode as dictionary/textbook as possible to be correct. P would prefer it to be more conversational in the areas where it tries to teach. P says it works well as a reference, but for teaching it's too textbook_*
* P would like to have hoverable popups that show what a concept is. E.g. if they hover over 'Priority Queue' they want to see what priority queue is
* The graph configuration options should be moved away from the controls - way too cluttered
* Choosing a start vertex is too much work, and not necessary for a beginner
* In general, it's overwhelming
* Difficult to understand without having a buddy explain things (For the record, I was very sparing in my explanations and only gave help when P had been stuck for some time and could not progress further)
* The big text explanations are not useful: "I ain't reading all that" - smaller hoverable explanations would be preferable
* The use of 'adjacent' (noun, not adjective) and 'neighbour' is confusing - stick to one
* Visualisation was more useful as it was less work
* P states that much of their confusion came from the fact that in visualisation, the graph inside the box is not interactive, and therefore they did not expect it to be interactive when it became necessary to in the DIY section. 

### Bugs found
* On firefox, the alignment of the text inside SVG circles is positioned further upwards
* Changing graph/start vertex can mess up the step - potential misconfiguration due to improper implementation of reset()
* Smaller screen size (P's laptop) led to boxes overlapping slightly