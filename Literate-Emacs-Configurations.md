[Org Mode](https://orgmode.org/) allows you to express your Emacs configuration as an Org Mode file instead of an Emacs Lisp file, allowing you to turn your Emacs configuration into a [literate program](https://en.wikipedia.org/wiki/Literate_programming). You can convert Start Emacs into a literate program by following these steps (inspired by [this post by Harry Schwartz](https://harryrschwartz.com/2016/02/15/switching-to-a-literate-emacs-configuration)):

1. Create a new file next to your Init File, called `configuration.org`.

2. Cut and paste all of your Init File into `configuration.org` within a Emacs Lisp source block:

```org
# configuration.org
#+begin_src elisp
  ;; Paste your init.el here...
#+end_src
```

3. Replace the contents if your Init File with a call to Org Babel, executing `configuration.org` as a literate program:

```elisp
;; init.el
(org-babel-load-file (expand-file-name "configuration.org" user-emacs-directory))
```

Your Emacs configuration is now a literate program!