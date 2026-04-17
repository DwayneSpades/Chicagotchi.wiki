There's two kinds of CPP/Lua functions:
### CPP->Lua functions, "Gameplay Functions".
Global functions defined in Lua, and are queried and called by CPP.
- callbacks for user-defined code
- things like exposing device features to lua

### Lua->CPP functions, "Engine Functions"
Engine functions are defined and registered in CPP, and called by Lua.
- performance-intensive operations like rendering