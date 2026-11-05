# Lua Functions - Object API [V 2.2]

Object API means Lua functions that are functions/methods of an object.

All of the object functions take a handle as an argument. This can often be omitted if the function is used with the colon notation. This is the most common use with object functions.

Syntax with the handle:

object.function(object-handle)

Syntax with colon operator:

object:function()

Most examples in the object subtopics use the colon operator notation.

## Subtopics

- Addr(handle[, handle[, boolean]])
- AddrNative(handle[, handle[, boolean]])
- Children(handle)
- Count(handle)
- Dump (handle)
- Export(handle, string, string)
- Get(handle, string[, integer])
- GetChildClass(handle)
- GetClass(handle)
- GetDependencies(handle)
- GetReferences(handle)
- GetFaderText(handle, {[string], [integer]})
- GetUIEditor(handle)
- GetUISettings(handle)
- HasActivePlayback(handle)
- Import(handle, string, string)
- Ptr(handle, integer)
- SetFader(handle, {[number], [boolean], [string]})
- Set(handle, string, string[, integer])
