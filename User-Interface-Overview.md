# User Interface Overview

**The MA3 plugin sandbox** offers two (proper) approaches to building UI inside a plugin. Choose based on complexity needs. The discovery of more custom UI objects grows every day.

This [MA Forums post](https://forum.malighting.com/forum/thread/5738-lua-ui/) has a lot of useful information and examples. This wiki is still being developed.

---

## Routes

| | [Global UI Functions](UI-Global-Functions) | [Custom UI Functions](UI-Custom-Functions) |
|---|---|---|
| **Complexity** | Low | High |
| **Lines of code** | Minimal | Can reach 1000+ easily |
| **Flexibility** | Limited | Full control |

---

## [Global UI Functions](UI-Global-Functions)

Built-in MA3 functions for simple interactions. No setup required.

Best for: confirmations, single inputs, basic feedback to the user.

Limitations: no custom layouts, restricted to function's abilities


## [Custom UI Functions](UI-Custom-Functions)

Build UI from scratch using MA3 display objects.

Best for: full plugin interfaces, User Experience, Full control over User Interface

Limitations: Can be quite time-consuming if you are starting from scratch, very little to no documentation exists for this.


### See Also
[Custom UI Functions](Forums-UI-Examples)
[Home](Home)

*Part of the [LXTater Devkitapedia](Home); Last updated 2026 - [Source on GitHub](https://github.com/LXTater/ma3-plugin-devkitapedia/)*