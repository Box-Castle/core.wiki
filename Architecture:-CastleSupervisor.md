This is the top level Actor in the Castle framework which has two purposes.  The first is providing a convenient place for specifying a strategy for handling various types of exceptions that can bubble up from the children.  The second is participating in the graceful shut down of the children.  There is a single Castle Supervisor Actor instance in the Castle process.

### Akka hierarchy
Parent: None, this is the top level actor

Children: [Worker Actor](Worker-Actor), [Leader Actor](Leader-Actor), and [Router Actor](Router-Actor).