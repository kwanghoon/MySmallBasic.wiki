## Abstract syntax tree classes for Small Basic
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
* ghi
* jkl

- Evaluatoion
* mno
* qpr
