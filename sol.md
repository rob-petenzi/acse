# Continue statement 
Implement continue `statement` that works both in while and do-while statements. If outside used outside of loop emit an error.
Needs to support nested loops.

## No nesting
If no nesting was required, just use a global `t_label` and reset it at each loop.

In comments there is list implementation, does not require to change parser.h
```git
diff --git a/acse/parser.h b/acse/parser.h
index 100112f..bcabbc2 100644
--- a/acse/parser.h
+++ b/acse/parser.h
@@ -24,8 +24,14 @@ typedef struct {
 typedef struct {
   t_label *lLoop; ///< Label to the beginning of the loop.
   t_label *lExit; ///< Label to the first instruction after the loop.
+  t_label *lPrevContinue; // label where the previous loop wants the continue statements to go to.
 } t_whileStmt;
 
+// New struct since we need to assign two labels
+typedef struct {
+  t_label *lLoop; ///< Label to the beginning of the loop.
+  t_label *lPrevContinue;
+}t_doWhileStmt;
 /**
  * @}
  */
diff --git a/acse/parser.y b/acse/parser.y
index 4039075..f217e6b 100644
--- a/acse/parser.y
+++ b/acse/parser.y
@@ -18,7 +18,7 @@
 
 // The program currently being compiled.
 static t_program *program;
-
+t_label *lCont = NULL;       // t_listNode *loop_stack = NULL
 void yyerror(const char *msg)
 {
   emitError(curFileLoc, "%s", msg);
@@ -50,6 +50,7 @@ void yyerror(const char *msg)
   t_label *label;
   t_ifStmt ifStmt;
   t_whileStmt whileStmt;
+  t_doWhileStmt doWhileStmt;
 }
 
 /*
@@ -70,11 +71,12 @@ void yyerror(const char *msg)
 %token TYPE
 %token RETURN
 %token READ WRITE ELSE
+%token CONTINUE
 
 // These are the tokens with a semantic value.
 %token <ifStmt> IF
 %token <whileStmt> WHILE
-%token <label> DO
+%token <doWhileStmt> DO
 %token <string> IDENTIFIER
 %token <integer> NUMBER
 
@@ -182,9 +184,20 @@ statement
   | return_statement SEMI
   | read_statement SEMI
   | write_statement SEMI
+  | continue_statement SEMI
   | SEMI
 ;
 
+continue_statement
+  : CONTINUE 
+  {
+    if (lCont == NULL) {     // if (loop_stack == NULL)
+      yyerror("continue outside of loop");
+      YYERROR;
+    }
     // t_listNode lCont = listGetNodeAt(loop_stack, 0)
+    genJ(program, lCont);
+  }
+
 /* An assignment statement stores the value of an expression in the memory
  * location of a given scalar variable or array element. */
 assign_statement
@@ -235,9 +248,11 @@ else_part
 while_statement
   : WHILE
   {
+    $1.lPrevContinue = lCont;
     // Assign a label at the beginning of the loop for the back-edge.
     $1.lLoop = createLabel(program);
     assignLabel(program, $1.lLoop);
+    lCont = $1.lLoop;
     // loop_stack = listInsert(loop_stack, $1.lLoop, 0) here instead of the two additions
   }
   LPAR exp RPAR
   {
@@ -251,6 +266,8 @@ while_statement
     genJ(program, $1.lLoop);
     // Assign the label to the end of the loop.
     assignLabel(program, $1.lExit);
+    // Restore previous continue value
+    lCont = $1.lPrevContinue;      // loop_stack = listRemoveNode(loop_stack, loop_stack)
   }
 ;
 
@@ -260,15 +277,18 @@ while_statement
 do_while_statement
   : DO
   {
+    $1.lPrevContinue = lCont;
     // Assign a label at the beginning of the loop for the back-edge.
-    $1 = createLabel(program);
-    assignLabel(program, $1);
+    $1.lLoop = createLabel(program);
+    assignLabel(program, $1.lLoop);
+    lCont = $1.lLoop;
     // loop_stack = listInsert(loop_stack, $1, 0)
   }
   code_block WHILE LPAR exp RPAR
   {
     // Generate a jump to the beginning of the loop to repeat the code block
     // if the condition is not equal to zero.
-    genBNE(program, $6, REG_0, $1);
+    genBNE(program, $6, REG_0, $1.lLoop);
+    lCont = $1.lPrevContinue;
     // loop_stack = listRemoveNode(loop_stack, loop_stack)
   }
 ;
 
diff --git a/acse/scanner.l b/acse/scanner.l
index 3d35cd5..959f933 100644
--- a/acse/scanner.l
+++ b/acse/scanner.l
@@ -81,6 +81,7 @@ ID                        [a-zA-Z_][a-zA-Z0-9_]*
 "return"                  { return RETURN; }
 "read"                    { return READ; }
 "write"                   { return WRITE; }
+"continue"                { return CONTINUE; }
 
 {ID}                      {
                             yylval.string = strdup(yytext);
```