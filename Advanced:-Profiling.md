## How do I enable it?

Profiling is disabled by default (to remove unnecessary calls to functions if not needed). To enable it, it is extremely easy.

In the source code, find the file `ConveyorSystem.h`. Go to line 17, where you can see the line
```cpp
#define EnableProfiling 0
```
Simply change the 0 to a 1, compile and run the editor. Unreal Insights will now be supported on several functions!