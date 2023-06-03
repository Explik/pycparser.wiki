Article from Wiki on eliben's original pycparser: [link](https://github.com/eliben/pycparser/wiki/FAQ#why-dont-ast-nodes-in-pycparser-have-parent-links)
Modified to show the advantages of the data property. 

Why don't AST nodes in pycparser have parent links?
---------------------------------------------------

Adding parent links / pointers to each and every node in **pycparser** is a lot of work, and would complicate the parser code considerably (as well as make it consume more memory). I see no real benefit in doing so, since parent links are only occasionally useful when walking the AST. 

Besides, parent links can be easily emulated. One simple way is to override the ``generic_visit`` method of ``NodeVisitor`` to keep a ``parent`` attribute when visiting a node's children:

.. sourcecode:: python

  def generic_visit(self, node):
     """ Called if no explicit visitor function exists for a 
          node. Implements preorder visiting of the node.
     """
     node.data['parent'] = self.current_parent

     oldparent = self.current_parent
     self.current_parent = node
     for c in node:
        self.visit(c)
     self.current_parent = oldparent

Now visitor methods can access ``node.data['parent']`` to get to the visited node's parent. It just costs us 3 lines of code - not much effort!

Python is a highly dynamic language, and much more interesting additions can be made with very small code changes - one example would be keeping a full stack of parents when traversing down into children. Don't forget that the whole ``NodeVisitor`` class is just 5 lines of code in 2 methods.