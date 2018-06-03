# Deprecated

This section is for an older version and deprecated.

To configure your prototypes, set `frame-workflow-prototype-alist` variable using the customization interface or using `setq`. 

## Writing Emacs Lisp code (with frame-purpose)

```emacs-lisp
(emacs-lisp :make-frame-function
                 (frame-purpose-make-frame :modes
                                           (quote emacs-lisp-mode))
                 :actions nil)
```

## Workspace for the web browser (EXWM)

This workspace automatically starts Firefox when it is created.

```emacs-lisp
(web :init-form
          (progn
            (start-process-shell-command "firefox" nil "firefox")
            (delete-other-windows)
            nil))
```