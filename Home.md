# Introduction
The Lintel API can be accessed by including `<Lintel.h>` in any application source files. While graphical/windowed renderers are planned for the future, only a text-based terminal renderer is currently supported.
Here's an example that draws a blank magenta screen:
```
// MyApp.cpp
#include <Lintel.h>

int main()
{
    Lintel::TRen renderer;
    renderer.setTitle("A Really Good Game")
    renderer.setBG(Lintel::TChar(' ', Lintel::MAGENTA, Lintel::MAGENTA));

    Lintel::Application app;
    app.RegisterTRen(&renderer);
    app.Run();
}
```
This documentation covers the public API, i.e. what the app-developer can access and use.