Inserting methods
-----------------

Once we have the planned out system for class method == instance method, searcher could insert the method together with class name. I.e. selecting `Int.succ` in searcher should add exactly this to the workspace. If it is supposed to be used as a class method then we're already there. If it is an instance method, a user can connect the self port, which does not differ _at all_ from the current flow, except it spares us the misleading "function not found: `succ`" error.