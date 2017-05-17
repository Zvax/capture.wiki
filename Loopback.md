Loopback can have some quirks, it appears my first need (a non duplicating hierarchical parent-child json structure) is unsupported, so I had to write it as a custom method.

 - install babel-presets-es2017
 - configure script to run the server with babel-node instead of node
 - use await, async and promises