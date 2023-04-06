0. External shell will be created as separate utility in Lua, let's name it `tdbg` which will use Tarantool as mere Lua interpreter, and for access to internal structures and modules. That's why go- or python-based solution will not fly here.

1. Integrate debugger support commands 'break', 'cont', 'watch', etc. (Borrow from Tarantool `luadebug.lua`)
2. All the useful goodies expected from REPL:
   * Lua syntax highlighting;
   * Persistent history;
   * Multiline;
   * Formatted/readable data inspection;
   * Auto-completion;
   * Command help;
   * Debugger (as in 1)
   Massively reuse https://github.com/giann/croissant for all relevant implementation;
3. SQL:
   * Syntax highlighting for SQL;
   * Tabulated output for executed queries;
   * Paging support;
   * Execution plans;
   * Counters;
4. Profiler(s) [from `luacov` to `sysprof`];
5. Integrated documentation for modules and functions;
