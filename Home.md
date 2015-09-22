I'll use this to list some of the stuff I've done with pikey.

First off, a couple of simple macros.

Probably one of the most useful so far that I've found.

``` common-lisp
(defmacro+ps -> (name function &rest args)
  `((@ ,name ,function) ,@args))
```

``` common-lisp
(-> console log "Honk") ;; console.log("Honk");
(-> console die) ;; console.die();
```

``` common-lisp
(defmacro+ps bind-event (name event &rest body)
  `((@ (@ (sel ,name)) bind) ,event ,@body))
```
