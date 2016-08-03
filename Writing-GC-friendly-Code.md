With all modern tools, languages and compilers you would think it is easy to write code. Well, it is to a certain extent but if you want a stable, high performance, low memory consumption application, there are still some things that require programmer's attention when coding. Do note, that tips, tricks and code snippets used here do not necessarily apply to all types of software development. These primarily target game development and should only be used after profiling your game application. In fact, some of these techniques will produce rather unreadable and ugly-looking code, so be careful.
Before going deep into the optimized code we first are going to briefly talk about why we should bother with garbage collection (GC) in the first place. Then, in later sections we'll have a look at some coding techniques that will help us in minimizing GC.

## Garbage Collection (Theory)

This is not a tutorial on Java memory types, so I'll be brief.
If you are unfamiliar with the terminology, it is best if you do some research in the area first and then come back to the tutorial.
Searching for "Java stack vs heap" should provide you with sufficient material.

Recall, in a Java application whenever the `new` keyword is used, an object will be allocated on the heap memory, provided that there is memory to allocate. Once all references to that object go out of scope, the object is marked for GC and the memory it occupies will be freed on the next GC run. There is nothing directly wrong with GC or how it works. However, the GC call is a relatively high-cost operation. While this is perfectly fine for normal applications, which typically don't load the CPU all the time, the GC calls might cause performance issues in games, which tend to utilize the CPU during most of the application lifetime.

## Loops

TODO: foreach, forEach

## Object Reuse

TODO: pools