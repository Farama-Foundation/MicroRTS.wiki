The framework provides a loop command represented by the instruction `for`. Following the DSL (see [DSL](https://github.com/santiontanon/microrts/wiki/Synthesis-of-Programmatic-Strategies-Framework---SynProS)) we can see that to compose the for structure (S3) we need a S4. 

### Simple Example
To compose, in code, an AST that represents the script `for(u) (build(Barrack,50,Down))`, we have to compose the following:<br>

line 1. `iCommandDSL c1 = new CommandDSL("build(Barrack,50,Down)");` <br>
line 2. `CDSL C1 = new CDSL(c1);`<br>
line 3. `S4DSL s4emp = new S4DSL(C1, new S4DSL(empty));`<br>
line 4. `S3DSL instance = new S3DSL(s4emp);`<be>

### For + IF Example