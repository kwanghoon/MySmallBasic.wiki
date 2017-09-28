## Abstract Syntax Tree Classes for Small Basic
- MySmallBasic supports all features of Small Basic with 12 keywords
- Stmt and Expr are two base classes for the other statement and expression classes inherit. Value is another base class for representing values such as string, number, boolean, and array. 
- These AST classes are in src/com/coducation/smallbasic/ directory.
 
<img src="https://github.com/kwanghoon/MySmallBasic/blob/master/MySmallBasic/docs/MySmallBasic_AST_ClassDiagram.gif" 
width=1200 height=400/>

## An Overview of the Internal Process of MySmallBasic
- Every Small Basic program in MySmallBasic goes through the following steps:

<img src="https://github.com/kwanghoon/MySmallBasic/blob/master/MySmallBasic/docs/internals.png" />

- Lexical analysis and Syntax analysis
  * The lexical analyzer implements a finite state automaton for a set of SmallBasic tokens. 
     - src/com/coducation/smallbasic/LexerAnalyzer.java
  * The syntax analyzer basically implements an LALR(1) grammar of SmallBasic programs.
     - src/com/coducation/smallbasic/Parser.java
     - This parser starts taking the following three files in runtime, the grammar, the goto-table, 
       and the shift-table, respectively, to perform the parsing of SmallBasic programs.
         * sb_grammar_rule.txt
         * sb_parsing_table.txt
         * sb_state_trans.txt
     - Be careful not to change the three text files.
     - We extend the basic grammar of SmallBasic to allow programmers to have (recursive) functions
       by writing a new extended grammar in <a href="https://github.com/kwanghoon/genlrparser/tree/master/grm/smallbasic">here (sb_ext_grammar_rule.txt, sb_ext_parsing_table.txt, sb_ext_state_trans.txt)</a>

- Basic Block Transformation
  * This step transforms an AST from the previous parsing step into a forest of ASTs each with a label. A basic block is a simple sequence of more than zero statements where no statement can go out of this block in the middle and there is no way to come in the middle of this block. 
  * SmallBasic allows a very free form of Goto statements, which cannot be easily supported by block-structured programming languages such as Java. So, we divide a SmallBasic program into a list of basic blocks where only the end of each basic block is allowed for a Goto statement to be placed. The end of each block can be a Goto statement, and the other statements than that cannot be Goto statements. 

  * For example,
```
     $main:
        Goto $L0
     $L0:
        I = 1
        Goto $L1
     $L1:
        If 1.0 <= 0.0 And I < 20 Or 1.0 > 0.0 And I >= 20 Then
           pic = Flickr.GetRandomPicture("mountains, river")
           GraphicsWindow.DrawResizedImage(pic, 0, 0, 640, 480) 
           I = I + 1.0
           Goto $L1
        EndIf
```

- Evaluation
  * The evaluator starts executing a block named `$main`, and it is based on so called the trampoline style. 
     - sr/com/coducation/smallbasic/Eval.java
  * After the basic block transformation, a SmallBasic program is converted into a forest of basic block ASTs named with labels. When a block is executed, the evaluator will either meet a Goto statement with a label to jump into or not. The next basic block to execute has the label of the Goto statement. When no Goto statement is at the end of the basic block, it means that it is time to finish the evaluation. 
  * The evaluator executes a train of blocks in the trampoline style as follows.
```
     public void eval() {
      env = new Env();
      env.label("$main"); // set the label of a staring block to execute

      while (env.label() != null) { // this evaluation will end when the label is null.
       Stmt stmt = bbEnv.get(env.label()); // get the label of a block to execute
       env.label(null); // reset the label
       eval(bbEnv, env, stmt);  // The Goto statement at the end of the block will set
                               //  the label of the next block to jump
       }
     }
```