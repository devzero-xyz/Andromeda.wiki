Andromeda has a lot of handlers when it comes to creating plugins. This page will show all the handlers available and explain them to you.

***
A generic thing that occurs in all of the handlers is the arguments that are placed inside them.
It's always ```def handler(irc, conn, event)```. You only need to use conn or irc at a time, this is because irc is an instance of the class conn.