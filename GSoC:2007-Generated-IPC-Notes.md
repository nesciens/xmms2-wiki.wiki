**Description of generated files**
----------------------------------

xmmsclient.h - header file that defines all the core methods and objects exposed by the ipc system. Serves the same basic purpose as the current xmmsclient.h

xmms\_\*\_cmds.h - These files define the structures that the server code can hook into to provide ipc commands and requests(requests may end up being implemented differently). This replaces the old XMMS\_CMD\_DEFINE stuff, although it could be implemented using it if the way the current system works isn't flexible enough.

ipc\_msg\_deserialize.c - Server-side file that can deserialize an incoming command and its arguments and pass it along to the appropriate point in the server(through the xmms\_\*\_cmds.h interface)

ipc\_msg\_gen.c - Server-side file that implements a replacement of the old process\_msg function in ipc.c It is not a perfect replacement yet(it doesn't do much in the way of error-checking(neither does any other generated code) or locking things that need to be locked) but it does pass things along to the appropriate function in ipc\_msg\_deserialize.c

ipc\_req\_deserialize.c - Client-side file that serves an analogous purpose to ipc\_msg\_deserialize.c, it deserializes an incomming command's return value.

ipc\_req\_gen.c - Client-side file that serves an analogous purpose to ipc\_msg\_gen.c, it takes an incomming command and gives it to the proper function in ipc\_req\_deserialize.c(same comments to ipc\_msg\_gen.c above apply here)

ipc\_cmds.c - Server-side function that implements all the functions from xmms\_\*\_cmds.h that register methods and objects exposed by ipc.

**Description of genipc.py**
----------------------------

It seems big and intimidating, but its not so bad(though it could do with a LOT of improvements...)

First, at the top of genipc.py, are all the variable definitions used. c\_map is a dictionary mapping types used in ipc.xml to types used in C c\_map\_internal is another mapping that is used to map to types that can be used inside the server. msg\_map maps to the names used in xmmsipc (for things like xmms\_ipc\_msg\_get\_uint32()). methodmap and propmap are sets of methods and properties of the various objects. They make it easy to iterate over all the methods or properties of an object w/o going over the xml tree every time.

Next a few convenience functions are described, mostly to cut down on code duplication throughout(though there is still quite a bit of that I haven't found a good way to deal with yet).

Where the code actually starts is all the way down at the bottom, with the standard python line if \_\_name\_\_ == "\_\_main\_\_". Here we start by loading in ipc.xml, try to create the genipc\_out dir if it doesn't already exist, and open up all the files that we are going to write to. Then it starts outputting the various headers of each of the files before it goes parsing the xml. How it goes about this is fairly straightforward, though the code isn't very clear. I tried to stick comments throughout it in strategic places at point I found confusing after going back and rereading, so I won't repeat that here. The other remaining functions I tried to write such that the names described what they did, and outputting a few debug lines into the files that it writes to should help clear up what each are doing/writing to(I have to do it sometimes).

**Description of ipc.xml**
--------------------------

I think the format is pretty self-explanatory, but I will explain some of here too.

Enums - these can list things like return values for commands or requests, etc.

Objects - These usually map 1-1 to objects on the server, like output-output or playlist-playlist.

Method - These are requests that operate on its parent object, like "hello" for the main object.

Properties - These are readable and/or writeable properties of objects that can be requested from a client. See [1](http://xmms2.org/wiki/Talk:Summer_of_Code_2007/Generated_IPC)

------------------------------------------------------------------------

[[tcoppi|User:Tcoppi]] 19:03, 29 June 2007 (CEST)

Note: IPC MSG argument format:

arg1:Object (main,playback,output,etc.)

arg2:actual CMD or PROP

arg3:type (CMD or PROP)

arg4...(CMD):arguments to the command

arg4(PROP):how often to send the property(now,on every change, etc.)

arg5(PROP):same as arg4, just an additional constraint, so you can do now and on\_every\_change

The code to handle this will be added to ipc.c and replace the current functions type\_and\_msg\_to\_arg(), xmms\_ipc\_cmd\_handle\_value(), process\_msg(), etc. with generated equivalents that handle the new msg format.

Also, a structure will have to be added in to ipc.c so the generated xmms\_object\_cmds\_register, xmms\_object\_props\_register, etc. functions can have a place to put the handles of the callbacks that handle the ipc commands/properties. The current way it is done, with an XMMS\_OBJECT and XMMS\_CMD\_DEFINE, it must be known at compile time what function will be used and the arguments to it, which are supposed to be handled in the xml. This could be generated, but I think not using that would be cleaner, but it would also be fairly trivial to switch back and forth, since the code dealing with that will be mostly generated(just change a few lines of python).

[[tcoppi|User:Tcoppi]] 03:51, 20 August 2007 (CEST)

The above is somewhat out of date, as I realized after implementing that some of the above fields(like arg3) are not necessary, but I won't change them for now.
