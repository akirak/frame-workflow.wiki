## Subjects

### Emacs Lisp

A frame for writing Emacs Lisp code.

```emacs-lisp
(frame-workflow-define-subject "emacs-lisp"
  :make-frame '(frame-purpose-make-mode-frame 'emacs-lisp-mode))
```

- Filter the buffer list with [frame-purpose.el](https://github.com/alphapapa/frame-purpose.el).

### Web browsing on EXWM

A frame for web browsing (using Firefox) in [EXWM](https://github.com/ch11ng/exwm/).

```emacs-lisp
(frame-workflow-define-subject "web"
  :layout '(progn
             (start-process-shell-command "firefox" nil "firefox")
             (delete-other-windows)))
```

- Firefox is started when the frame is created.
