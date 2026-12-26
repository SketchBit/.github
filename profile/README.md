<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="banner-still.svg">
  <img src="banner.svg" alt="SketchBit. Write it. See it." width="100%">
</picture>

Oh, hello.

SketchBit is an experiment I'm working on: something like Mermaid, but made for studying computer science. You write a few lines of text, and a tree, a graph or a piece of memory grows out of it.

## Then it moves

An algorithm is a list of steps, and in each one you write only what changed. SketchBit works out the rest: what moves, what comes in, and what leaves.

<img src="bfs.gif" alt="Breadth-first search: five nodes of a graph go through a queue, step by step" width="100%">

Swap two cells, and they trade places.

<img src="sort.gif" alt="Sorting an array of 0, 1 and 2 with three pointers: lo, mid and hi" width="100%">

It knows about memory too: the stack, the heap, and the pointers between them.

<img src="memory.gif" alt="A new node goes in at the head of a linked list in C++" width="100%">

## Write it, or drag it

The text and the picture are one thing. Type a line and the picture follows. Drag a node, and the line writes itself.

<img src="edit.gif" alt="In the playground: a line adds two nodes, the completion fills one, and a node is dragged to another place" width="100%">

## Not only trees

<img src="gallery.svg" alt="Nine kinds of diagrams: bst, hashmap, trie, btree, er, timeline, classes, bars and matrix" width="100%">

## How it is built

<img src="repositories.svg" alt="website uses brand, editor and engine. obsidian-plugin uses editor and engine. editor uses engine." width="100%">

Yes, SketchBit drew this one too.

---

It's still very much a work in progress, and the code is private for now. I'll probably release it once it feels ready. Until then, there's more work to do.
