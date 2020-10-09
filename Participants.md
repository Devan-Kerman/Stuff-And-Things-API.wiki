Participants are the core of the Stuff And Things API. They represent a container, that u can take stuff out of, or put things in and that's it. The implementation is totally [opaque](https://github.com/Devan-Kerman/Stuff-And-Things-API/wiki/Opacity), this means the interface's methods are intentionally vauge.\
`int take(Transaction transaction, Object type, int amount);` and `int push(Transaction transaction, Object type, int amount);`

| Parameter   | Description                  |
| ----------- | -----------------------------|
| transaction | The current transaction state|
| type        | The type of the thing        |
| amount      | The amount of the type       |
| \<return\>    | The amount not taken, or the amount leftover|

the take method is what you call for taking an amount of something out of the container, and push for putting things into it.

**push / add**\
![push image](https://github.com/Devan-Kerman/Stuff-And-Things-API/blob/master/wiki/push.png)\

**take / pull**\
![pull image](https://github.com/Devan-Kerman/Stuff-And-Things-API/blob/master/wiki/pull.png)\
