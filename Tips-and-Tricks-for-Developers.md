# Debugging
Use your favourite tools (IDE, gdb, valgrind ...).

Example crash investigation start on Linux:

    # build the project with debugger information included
    $ make clean
    $ make all WITH_DEBUGINFO=1
    
    # start GDB and run the game until it crashes
    $ gdb ./ja2
    (gdb) run
    
    # inspect the callstack
    (gdb) backtrace

Define _DEBUG to get extra debug output.