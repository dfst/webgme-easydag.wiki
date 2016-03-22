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