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

``` common-lisp
(defmacro+ps sel (name)
  `($ ,name))

(defmacro+ps $. (name)
  `(@ (sel ,name)))

(defmacro+ps on (what event &rest body)
  `((@ ,what on) ,event ,@body))

(defmacro+ps bind-event (name event &rest body)
  `((@ (@ (sel ,name)) bind) ,event ,@body))

(defmacro+ps selector-ready (selector &rest body)
  `((@ (@ ($ ,selector)) ready) ,@body))

```