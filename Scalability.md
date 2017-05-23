The app in its current state is not scalable because of following reasons:
1. Socket connections with servers.
    >Can be solved by using a socket.io adaptor shared among multiple servers like [socket.io-redis](https://www.npmjs.com/package/socket.io-redis)
2. State-full mapping of usernames and game rooms in servers
   > Can be solved by adding a database element instead of storing in-memory.