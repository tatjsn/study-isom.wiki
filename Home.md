# Environtment Setup

emacs + web-mode + flycheck + eslint

## emacs
* Install eslint (npm)
* Install flycheck http://www.flycheck.org/manual/latest/Installation.html#Installation
* Activate flycheck http://www.emacswiki.org/emacs/Flycheck
```lisp
(add-hook 'after-init-hook #'global-flycheck-mode)

;; https://github.com/purcell/exec-path-from-shell
;; only need exec-path-from-shell on OSX
;; this hopefully sets up path and other vars better
(when (memq window-system '(mac ns))
  (exec-path-from-shell-initialize))

(with-eval-after-load 'flycheck
  ;; use eslint with web-mode for jsx files
  (flycheck-add-mode 'javascript-eslint 'web-mode)
)
```
* (Optional) Install jshint(npm) for JSON files
