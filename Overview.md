In order to promote productivity (a design principle driving EasyDAG), the user should be able to (optionally) use vim-inspired keybindings to interact with the models.

# Design Goals
The user should be able to interact with the model in a concise, efficient way. The natural, compositional nature of vim commands (such as "c5w = **c**hange **5** **w**ords") is very appealing and is the goal for this feature of EasyDAG. Ideally, the commands will also be familiar for vim users while remaining intuitive enough for the novice as well (or they can simply be disabled). However, it is worth noting that a strict adherence/conversion of the vim key commands is also not desired as this could result in commands that, although intuitive for text manipulation, are unintuitive in a modeling environment.

In short, the design goals for this feature are:
+ Efficient
+ Intuitive

# Design Concepts

## Modes
Three modes are supported: `command`, `attribute`, `visual`. `Command` mode is the default/initial mode. Unless specified, this document assumes the user is in `command` mode.

`Attribute` mode is used for editing attributes in a node. `Visual` mode works like vim; that is, it allows the user to select a number of nodes (visually) and then execute a command on the selected nodes (or exit `visual` mode).

## Compositional Commands
As mentioned in the "Design Goals" section, (most) commands should be able to be composed:

```
<action> [amount/duration] <structure>
```

where `action` is an action like "copy", "delete", etc, (outlined in detail in `actions`). `Amount/Duration` refers to something like a number or a command like "until" or "find". If not provided, it will assume `1`. `Structure` refers to graph structures analogous to "word" and "line" in vim.

If no `action` is provided, it will simply move the cursor be the given `[amount/duration]`.

"Search" is another special type of command.

## Actions
There are a number of actions supported:
- copy
- paste
- splice - delete the given node(s) and try to splice successors and predecessors
- delete - should this be an option for splice?

Solitary actions:
- undo
- add - create a node after the given node
- insert - create a node between the selected node and it's predecessor
- inspect/expand - open the node and select the first attribute
- open - set the selected node to activeNode

## Structure
Structure is used in vim to allow a larger vocabulary for composing commands. Examples include:
- words
- sentences
- matching parenthesis
- etc

Fundamentally, this depends on recognizing some structure in the text (ie, words, sentences, etc) which allow the user to compose commands.

Similarly, in directed acyclic graphs, some structures are:
+ forks - a node with multiple children
+ merges - a node with multiple parents
+ paths...?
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
