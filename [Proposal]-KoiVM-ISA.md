# Thoughts on the KoiVM ISA

*Note:* Items marked with **`[SYMBOL]`** could possibly be related:
- **`[C]:`** Function calls

## What might be needed to get a recursive Fibonacci working
- Conditionals
- Arithmetic
- Numbers
- Jumps, function calls and recursion: **`[C]`**
    - If function calls can be made as cheap as possible (essentially, simply jumps), then there would probably be no need for explicit loop constructs.
- Would the call stack be separate from the data stack? **`[C]`**
    - This could go either way. Could possibly make things much harder or much easier. Not sure.

## Further work
- Make it possible to set some arbitrary `<label>` as the return address before a jump/call **`[C]`**
    - Would allow for continuation style programming and co-routines?
- How do we handle memory management?
    - One way would be to grow and shrink the stack accordingly and offer instructions to do so with arbitrary length (probably only need an instruction to grow the stack since we can automatically shrink it with a heuristic).
        - Would require an elaborate data structure to handle quite a few different cases efficiently.
- Bytecode and assembler.
- Program checker?
- How do we handle IO & co.?
    - What about things like environment variables, command-line arguments and errno?
    - Dynamic shared object loading and support for the C calling convention? This means we could dynamically load `libc` but would require some native machine assembly code in the VM to push KoiVM function arguments onto the C stack and make a function call (which would be nice to avoid).
- Optimization:
    - Recognition of some instruction patterns in the VM? I think most of this should be done in the assembler, but some such decisions cannot be made until runtime information is available.
    - An optimizing assembler.
- Assembler-defined macro instructions.
- Profiling and memory consumption statistics built into the VM.

## Parallel programming
- Spawn/sync as work-stealing parallel programming constructs. **`[C]`**

## More thoughts on features for parallel programming
- Spawn calls have to return in the exact sequence they were called so that results are put on the caller stack in the expected order:
    - The downside is, in order to get maximum performance out of parallelism, algorithms have to be rewritten from their canonical (parallel) form to adapt to this limitation.

## Thoughts on state and remote computations
- State dump and resume?
    - Ultimately one should be able to dump part of or the entire program state, send it over to another machine and resume the computation there.
    - Potentially, an (independent, stateless) part of the program state (or computation tree) could be dumped, sent over to another machine, and the result sent back to the master (or caller, or parent). This would allow seamless distributed computing. **`[C]`**
- We should discuss purity and state as part of the bytecode semantics.

## Libraries?
- Parsing: assembler/instruction-level code to AST
- Encoding: AST to binary/bytecode format
- Decoding: Binary/bytecode format to AST
- Execution: AST to execution result?