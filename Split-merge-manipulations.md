![](http://i.imgur.com/Hnntdlx.jpg)

As seen in the image, the split/merge manipulations intend to condense many common manipulations (which abstractly push things up or down the math tree, changing their depth).

However, I recently realized that in fact a lot of these are in fact instances of what should be called **split all**, and **merge all**.

A **split** is when you consider a node in the tree and you "split off" one of its children, so that the child becomes a child of the parent of the original node (should make drawing of this).

A **merge** is precisely the opposite process.

The split/merge manipulation should do this for an individual child (which you should select). split all / merge all do it for all children of a node. At the moment these two things are mixed up in the split/merge manips, and we need to fix this.