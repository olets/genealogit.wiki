genealogit is a command line app for visualizing and playing with family trees. It uses **Git as a visualization tool**. The Git work is handled by **Bash**. The other code is in **Node.js** (written in **Typescript** in fact but currently without typing). The CLI support is conferred by **oclif**. The family tree data can be **GEDCOM** or a custom simple **JSON** or **YAML** format.

## Building the tree

Given a family of three people where one ("Child") is the child of the other two ("Parent 1" and "Parent 2"), where each person has an ID:

1. For every person in the tree, create an orphan branch and a single commit. This is a "person".
    ```
    * Child (ID 1)      * Parent 1 (ID 2)      * Parent 2 (ID 3)
    ```
1. Graft every person in the tree onto their parents.
    ```
    *   Child
    |\
    | * Parent 2
    *   Parent 1
    ```

That alone can build an arbitrarily complex family tree. Note however that, because the fundamental way two people are connected is through an ancestor/descendant relationship, childless partnerships cannot be captured.


## Visualizing the tree

Once that tree exists, you can visualize it the way you can visualize any Git repo's branches:

```shell
# Show the Git log (`git log`) as as graph (`--graph`).
# Mark the branches (`--branches`)
# And represent each commit with its commit message (`--pretty=%s`)

git log --graph --pretty=%s --branches
```

That could look like this:

```
* Mother's Maternal Cousin's Child (14)
*   Mother's Maternal Cousin (13)
|\
| * Mother's Maternal Aunt's Spouse (12)
*   Mother's Maternal Aunt (11)
|\
| | * Uncle's Grandchild (15)
| | *   Uncle's Child (7)
| | |\
| | | * Maternal Uncle's Spouse (8)
| | *   Uncle (6)
| | |\
| | | | *   Root (1)
| | | | |\
| | | | | * Father (3)
| | | | * Mother (2)
| | | |/|
| | |/|/
| | | * Grandfather (5)
| | * Grandmother (4)
| |/|
|/|/
| * Mother's Maternal Grandfather (10)
* Mother's Maternal Grandmother (9)
```

## Showing the relationships between two people

The names we give to the blood relationships between two people are based their common ancestor and generations of separation.

In English it's:

```
Find the common ancestor

Count the generations between the common ancestor and each of the people.

If the lesser of those generation counts is zero then

  If the other is separated from the common ancestor by one degree, it's a PARENT-CHILD relationship

  Otherwise it's a (<GREATER DEGREES OF SEPARATION> x "GREAT") GRANDPARENT-GRANDCHILD relationship

Otherwise if the lesser of the two generation counts is one then
  It's a ((<GREATER DEGREES> - 2) x "GREAT") AUNT/UNCLE-NEPHEW/NIECE relationship
Otherwise the two are <GREATER>th COUSINS, (<GREATER> - <LESSER>) REMOVED
```

    The Git commands for this are
    ```shell
    # create a branch that is disconnected from all existing branches
    git checkout --orphan="<name>"
    # make an empty commit
    git commit --allow-empty -m "<name> (<id>)"
    ```