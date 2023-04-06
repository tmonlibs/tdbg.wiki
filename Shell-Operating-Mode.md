Default mode is Lua, 
- unless `-d` option provided in the command line. In this case, operating mode is immediately switched to `Debug` mode;
- or if `.sql` file provided in command-line, in that case mode is switched to `SQL`;

1. `Lua` mode

Entering Lua data similar to Tarantool console.

Nested resultant data is serialized in `Lua`, `JSON`, `YAML` formats;

Change to `SQL` mode via `\set mode sql` or `\set language sql`;

Change to the debugging mode via `run` or `continue` commands (or `\run`/`\cont` for consistency matter);

Tabulated mode for streaming resultant data is activated via `\set output table`, but default it's `\set output lua`;

All defaults could be changed via config file `.tdbg.profile`, which is using simple INI/TOML format.

2. `SQL` mode

Expect DDL/DML/DQL in command line, highlight appropriately;

Results of DQL/DML commands will be displayed in a tabulated mode, which could be changed to any supported display modes (i.e. 'JSON' or 'YAML' or even 'Lua').

3. `Debug` mode

A debug session could be initiated via `run` or `continue` command. Supports breakpoints `break`, and data visualization via `print`. 

> Data visualizaed in the currently selected output mode, which might be `lua`, 'json`, 'yaml' or 'table`)

If we were supporting display of Lua/LuaJIT internal information (such as bytecode for the given function) then this information will be available in default Lua session and in the debugger mode.
