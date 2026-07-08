# Break statement
Implement break, works with nested loops
```git
diff --git a/acse/parser.h b/acse/parser.h
index bcabbc2..a659f9f 100644
--- a/acse/parser.h
+++ b/acse/parser.h
@@ -25,12 +25,15 @@ typedef struct {
   t_label *lLoop; ///< Label to the beginning of the loop.
   t_label *lExit; ///< Label to the first instruction after the loop.
   t_label *lPrevContinue; // label where the previous loop wants the continue statements to go to.
+  t_label *lPrevBreak;
 } t_whileStmt;
 
 // New struct since we need to assign two labels
 typedef struct {
   t_label *lLoop; ///< Label to the beginning of the loop.
+  t_label *lExit;
   t_label *lPrevContinue;
+  t_label *lPrevBreak;
 }t_doWhileStmt;
 /**
  * @}
diff --git a/acse/parser.y b/acse/parser.y
index f217e6b..b0166d6 100644
--- a/acse/parser.y
+++ b/acse/parser.y
@@ -19,6 +19,7 @@
 // The program currently being compiled.
 static t_program *program;
 t_label *lCont = NULL;
+t_label *lBreak = NULL;
 void yyerror(const char *msg)
 {
   emitError(curFileLoc, "%s", msg);
@@ -71,7 +72,7 @@ void yyerror(const char *msg)
 %token TYPE
 %token RETURN
 %token READ WRITE ELSE
-%token CONTINUE
+%token CONTINUE BREAK
 
 // These are the tokens with a semantic value.
 %token <ifStmt> IF
@@ -185,9 +186,19 @@ statement
   | read_statement SEMI
   | write_statement SEMI
   | continue_statement SEMI
+  | break_statement SEMI
   | SEMI
 ;
 
+break_statement
+  : BREAK
+  {
+    if (lBreak == NULL) {
+      yyerror("break outside of loop");
+      YYERROR;
+    }
+    genJ(program, lBreak);
+  }
 continue_statement
   : CONTINUE 
   {
@@ -249,15 +260,17 @@ while_statement
   : WHILE
   {
     $1.lPrevContinue = lCont;
+    $1.lPrevBreak = lBreak;
+    $1.lExit = createLabel(program);
     // Assign a label at the beginning of the loop for the back-edge.
     $1.lLoop = createLabel(program);
     assignLabel(program, $1.lLoop);
     lCont = $1.lLoop;
+    lBreak = $1.lExit;
   }
   LPAR exp RPAR
   {
     // Generate a jump out of the loop if the condition is equal to zero.
-    $1.lExit = createLabel(program);
     genBEQ(program, $4, REG_0, $1.lExit);
   }
   code_block
@@ -268,6 +281,7 @@ while_statement
     assignLabel(program, $1.lExit);
     // Restore previous continue value
     lCont = $1.lPrevContinue;
+    lBreak = $1.lPrevBreak;
   }
 ;
 
@@ -278,16 +292,21 @@ do_while_statement
   : DO
   {
     $1.lPrevContinue = lCont;
+    $1.lPrevBreak = lBreak;
     // Assign a label at the beginning of the loop for the back-edge.
     $1.lLoop = createLabel(program);
+    $1.lExit = createLabel(program);
     assignLabel(program, $1.lLoop);
     lCont = $1.lLoop;
+    lBreak = $1.lExit;
   }
   code_block WHILE LPAR exp RPAR
   {
     // Generate a jump to the beginning of the loop to repeat the code block
     // if the condition is not equal to zero.
     genBNE(program, $6, REG_0, $1.lLoop);
+    assignLabel(program, $1.lExit);
+    lBreak = $1.lPrevBreak;
     lCont = $1.lPrevContinue;
   }
 ;
diff --git a/acse/scanner.l b/acse/scanner.l
index 959f933..4458a25 100644
--- a/acse/scanner.l
+++ b/acse/scanner.l
@@ -81,7 +81,7 @@ ID                        [a-zA-Z_][a-zA-Z0-9_]*
 "return"                  { return RETURN; }
 "read"                    { return READ; }
 "write"                   { return WRITE; }
-"continue"                { return CONTINUE; }
+"break"                   { return BREAK; }
 
 {ID}                      {
                             yylval.string = strdup(yytext);
```