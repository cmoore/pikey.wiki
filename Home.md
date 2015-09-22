I'll use this to list some of the stuff I've done with pikey.

First off, a couple of simple macros.

``` common-lisp
(defmacro+ps -> (&rest body)
  `(chain ,@body))

(defmacro+ps _ (function &rest body)
  `(-> _ (,function ,@body)))
```
