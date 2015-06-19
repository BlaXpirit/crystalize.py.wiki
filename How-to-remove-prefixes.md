```diff
@@ -85,6 +85,13 @@ code = []
 # `lib ...`
 lib_name = 'Lib'
 
+def remove_cp(s):
+    if s.startswith('cp'):
+        s = s[2:]
+    elif s.startswith('CP_'):
+        s = s[3:]
+    return s
+
 
 # The `rename_` functions accept names that are present in C and return the names that will be used in Crystal code
 
@@ -94,11 +101,11 @@ def rename_identifier(name):
 
 # Used for constants
 def rename_const(name):
-    return unkeyword(to_snake_upper(name))
+    return unkeyword(to_snake_upper(remove_cp(name)))
 
 # Used for functions
 def rename_func(name):
-    return rename_identifier(name)
+    return rename_identifier(remove_cp(name))
 
 # Detects native types and returns their analog in Crystal, or None if it is not a native type
 def native_type(name):
@@ -127,7 +134,7 @@ def native_type(name):
                 return repl(m)
 
 def rename_type(name, lib=None):
-    return unkeyword(native_type(name) or to_capitals(name))
+    return unkeyword(native_type(name) or to_capitals(remove_cp(name)))
 
 # Counter used to name anonymous structs
 anonymous_counter = 0
```