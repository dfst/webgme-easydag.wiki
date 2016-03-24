In order to promote productivity (a design principle driving EasyDAG), the user should be able to (optionally) use vim-inspired keybindings to interact with the models.

# Design Goals
The user should be able to interact with the model in a concise, efficient way. The natural, compositional nature of vim commands (such as "c5w = **c**hange **5** **w**ords") is very appealing and is the goal for this feature of EasyDAG. Ideally, the commands will also be familiar for vim users while remaining intuitive enough for the novice as well (or they can simply be disabled). However, it is worth noting that a strict adherence/conversion of the vim key commands is also not desired as this could result in commands that, although intuitive for text manipulation, are unintuitive in a modeling environment.

In short, the design goals for this feature are:
+ Efficient
+ Intuitive

# Draft of Commands
+ **h,j,k,l** - move left, down, up, right, respectively
+ **a** - create a node after the given node (same as clicking the plus icon)
+ **i** - add a node add the parent of the given node (and child of the current parent)
+ **c** - copy the given nodes
+ **p** - paste the copied nodes
+ **u** - undo the last command
+ **x** - delete the given node and splice the successor/predecessor. If we cannot splice them, delete the subtree (like**d**)
+ **v** - visual mode
+ **ESCAPE** - exit special modes (visual, etc) and return to command mode

# General thoughts and brainstorming
### Structure
Structure is used in vim to allow a larger vocabulary for composing commands. Examples include:
+ words
+ sentences
+ matching parenthesis
+ etc

Fundamentally, this depends on recognizing some structure in the text (ie, words, sentences, etc) which allow the user to compose commands.
Similarly, in directed acyclic graphs, some structures could be:
+ forks (ie, a node with multiple children)
+ merges (ie, a node with multiple parents)
+ paths
+ custom
    + using "find" techniques

### Find
Closely related to "Structure" is the concept of finding a specified structure in the graph. Unlike the previous section, this allows the user to specify a structure with some amount of precision (ie, they can use wildcards, etc).
In this case, structure can be specified in many ways:
+ matching a node
    + by meta type
    + by attribute
        + enum
            + select one or more options
        + integer/float
            + =
            + <
            + >
        + text
            + =
    + by relationships?
        + incoming/outgoing edges?
            + probably not necessary
        + leaf vs parent
+ visual selection

In some ways, this could resemble SQL where the meta types are the tables and the instances (w/ the given attributes, etc) are the entries.

# Additional Concepts/Features
+ Find-and-replace would be very valuable but very different in a graphing environment. It could have two different types:
    + Replace single node type with another
    + Replace node structure with another
+ Vim provides many commands for quick movement (such as **w**, **e**, **b**, **%**). It would be good to have graph structures to support for analogous types of commands. Potential structures:
    + fork in the graph
    + merge in the graph
    + matching paths
        + 
