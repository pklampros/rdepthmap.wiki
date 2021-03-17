The igraph library allows plotting a graph as a tree from a specific node

Set `root=<id>` with the id of the node to start from

Set `asp = 0` for the graph to expand to take the whole image
```
plot.igraph(graph, layout = layout_as_tree(graph, root = 1, circular = FALSE, flip.y = FALSE), asp = 0)
```