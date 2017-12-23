# Introduction (OUTDATED: being renewed)

Hi! Here's the tutorial for Werewolf: a handy Emacs file manager.

Here's general Werewolf usage:

* Instant file visiting. Very handy for multi-file editing (e.g., sourcecode files)
* General file and directory manipulations (Create/Copy/Rename/Remove)
* Command execution (especially with filenames as arguments)
* Extension-based automatic command execution (e.g., 'mplayer %f' for avi's and mpeg's)

Now the question is: **WHY YET ANOTHER??**

Here's the answer: it is very handy when correctly integrated with Emacs, no extra button presses required. Without correct Emacs integration it's yet another file manager. Nothing else.

# Initial step: effective Emacs usage

For using Werewolf effectively you have to be skillfull Emacs user already.
If you're not yet, then read and practive Emacs tutorial first to get some skills.
Here I'll give you some advanced tricks.

If you are advanced Emacs user, you probably have '~/.emacs' file fitting you personal requipments.
I'll show you some adjustments in my '~/.emacs' file.
Some of them will be needed for effective Werewolf usage, the others simply make common things happen faster.

By the way, I prefer to use Emacs inside terminal using 'emacs -nw' (I use URXVT) rather than X-Window mode.
If you prefer X-Window you may need tune up something for your personal needs.

Here's the whole '~/.emacs' code commented out (so it will not work until uncommented).
I suggest you to append it to your '~/.emacs' file and uncomment it as long as you start using it so you can memorize features step-by-step (don't forget to uncomment yourself, you won't be reminded too much here):

`;; ;; Language/location stuff:`
`;; (setq unibyte-display-via-language-environment nil) ;; We use utf-8 here`
`;; (set-language-environment "UTF-8")`
`;; (set-terminal-coding-system 'utf-8)`
`;; (set-keyboard-coding-system 'utf-8)`
`;; (set-default-font "9x15") ;; That's for X-Window version`

`;; (setq calendar-latitude 56.133333)`
`;; (setq calendar-longitude 47.25)`
`;; (setq calendar-location-name "Cheboksary") ;; Hello from Cheboksary:))`

`;; ;; Settings:`
`;; (put 'upcase-region 'disabled nil)`
`;; (column-number-mode 1) ;; More information than in default mode`
`;; (setq inhibit-startup-message t) ;; No annoying startup message`
`;; (global-font-lock-mode t) ;; Bring some color`
`;; (if (fboundp 'menu-bar-mode) (menu-bar-mode -1)) ;; No more menu bar`
`;; (require 'lua-mode) ;; Lua mode`
`;; (add-hook 'c-mode-common-hook '(lambda () (c-set-style "stroustrup"))) ;; Preferable C identation mode`

`;; ;; Key bindings:`
`;; (define-key global-map "\C-x\C-j" ;; Really useful mapping:`
`;;   '(lambda ()`
`;;      "Invoking 'bash' in terminal using current working directory"`
`;;      (interactive)`
`;;      (let* ((wd default-directory)`
`;; 	    (buffer (get-buffer-create "*terminal*")))`
`;;        (set-buffer buffer)`
`;;        ;; If no process, or nuked process, crank up a new one and put buffer in`
`;;        ;; term mode.  Otherwise, leave buffer and existing process alone.`
`;;        (cond ((not (term-check-proc buffer))`
`;; 	      (term-mode)      ; Install local vars, mode, keymap, ...`
`;; 	      (setq default-directory (concat wd "/"))`
`;;  	      (term-exec buffer "'bash'" "/bin/bash" nil nil)))`
`;;        (term-mode)`
`;;        (term-char-mode)`
`;;        (switch-to-buffer buffer))))`

`;; (define-key global-map "\C-x\C-m"`
`;;   '(lambda ()`
`;;      "Invoking 'make run' in terminal using current working directory"`
`;;      (interactive)`
`;;      (let* ((wd default-directory)`
`;; 	    (buffer (get-buffer-create "*terminal*")))`
`;;        (set-buffer buffer)`
`;;        ;; If no process, or nuked process, crank up a new one and put buffer in`
`;;        ;; term mode.  Otherwise, leave buffer and existing process alone.`
`;;        (cond ((not (term-check-proc buffer))`
`;; 	      (term-mode)      ; Install local vars, mode, keymap, ...`
`;; 	      (setq default-directory (concat wd "/"))`
`;; 	      (term-exec buffer "'make run'" "make" nil (make-list 1 "run"))))`
`;;        (term-mode)`
`;;        (term-char-mode)`
`;;        (switch-to-buffer buffer))))`

`;; (define-key global-map "\C-x\C-i" 'werewolf) ;; Call The Werewolf itself`
`;; (define-key global-map "\C-x\C-u"`
`;;   '(lambda ()`
`;;      "Kill current buffer and enter Werewolf"`
`;;      (interactive) (kill-buffer (current-buffer)) (werewolf)))`
`;; (define-key global-map "\C-x\C-l" 'goto-line)`
`;; (define-key global-map "\C-x\C-r" 'replace-string)`
`;; (define-key global-map "\C-x\C-p"`
`;;   '(lambda ()`
`;;      "Go to beggining of file"`
`;;      (interactive) (goto-char (point-min))))`
`;; (define-key global-map "\C-x\C-n"`
`;;   '(lambda ()`
`;;      "Go to end of file"`
`;;      (interactive) (goto-char (point-max))))`
`;; (define-key global-map "\C-x\C-d"`
`;;   '(lambda ()`
`;;      "Switch to other (next to current) buffer"`
`;;      (interactive) (switch-to-buffer (other-buffer))))`
`;; (define-key global-map "\C-x\C-o" 'other-window)`
`;; (define-key global-map "\C-x\C-a" 'comment-region)`
`;; (define-key global-map "\C-x\C-e" 'uncomment-region)`
`;; (define-key global-map "\C-x\C-k"`
`;;   '(lambda ()`
`;;      "Kill current buffer"`
`;;      (interactive) (kill-buffer (current-buffer))))`
`;; (define-key global-map "\C-w" 'backward-kill-word) ;; Readjusting default binding of C-W`
`;; (define-key global-map "\C-r" 'kill-region) ;; Killing region comes here`

# Explanation

 Some language/location stuff:

`;; Language/location stuff:`
`(setq unibyte-display-via-language-environment nil) ;; We use utf-8 here`
`(set-language-environment "UTF-8")`
`(set-terminal-coding-system 'utf-8)`
`(set-keyboard-coding-system 'utf-8)`
`(set-default-font "9x15") ;; That's for X-Window version`

`(setq calendar-latitude 56.133333)`
`(setq calendar-longitude 47.25)`
`(setq calendar-location-name "Cheboksary") ;; Hello from Cheboksary:))`

Settings adjustments:

`;; Settings:`
`(put 'upcase-region 'disabled nil)`
`(column-number-mode 1) ;; More information than in default mode`
`(setq inhibit-startup-message t) ;; No annoying startup message`
`(global-font-lock-mode t) ;; Bring some color`
`(if (fboundp 'menu-bar-mode) (menu-bar-mode -1)) ;; No more menu bar`
`(require 'lua-mode) ;; Lua mode`
`(add-hook 'c-mode-common-hook '(lambda () (c-set-style "stroustrup"))) ;; Preferable C identation mode`

Key bindings (the essence of the magic).
Most of them are self-explained:

`;; Key bindings:`
`(define-key global-map "\C-x\C-j" ;; Really useful mapping:`
  `'(lambda ()`
     `"Invoking 'bash' in terminal using current working directory"`
     `(interactive)`
     `(let* ((wd default-directory)`
	    `(buffer (get-buffer-create "*terminal*")))`
       `(set-buffer buffer)`
       `;; If no process, or nuked process, crank up a new one and put buffer in`
       `;; term mode.  Otherwise, leave buffer and existing process alone.`
       `(cond ((not (term-check-proc buffer))`
	      `(term-mode)      ; Install local vars, mode, keymap, ...`
	      `(setq default-directory (concat wd "/"))`
 	      `(term-exec buffer "'bash'" "/bin/bash" nil nil)))`
       `(term-mode)`
       `(term-char-mode)`
       `(switch-to-buffer buffer))))`

`(define-key global-map "\C-x\C-m"`
  `'(lambda ()`
     `"Invoking 'make run' in terminal using current working directory"`
     `(interactive)`
     `(let* ((wd default-directory)`
	    `(buffer (get-buffer-create "*terminal*")))`
       `(set-buffer buffer)`
       `;; If no process, or nuked process, crank up a new one and put buffer in`
       `;; term mode.  Otherwise, leave buffer and existing process alone.`
       `(cond ((not (term-check-proc buffer))`
	      `(term-mode)      ; Install local vars, mode, keymap, ...`
	      `(setq default-directory (concat wd "/"))`
	      `(term-exec buffer "'make run'" "make" nil (make-list 1 "run"))))`
       `(term-mode)`
       `(term-char-mode)`
       `(switch-to-buffer buffer))))`

`(define-key global-map "\C-x\C-i" 'werewolf) ;; Call The Werewolf itself`
`(define-key global-map "\C-x\C-u"`
  `'(lambda ()`
     `"Kill current buffer and enter Werewolf"`
     `(interactive) (kill-buffer (current-buffer)) (werewolf)))`
`(define-key global-map "\C-x\C-l" 'goto-line)`
`(define-key global-map "\C-x\C-r" 'replace-string)`
`(define-key global-map "\C-x\C-p"`
  `'(lambda ()`
     `"Go to beggining of file"`
     `(interactive) (goto-char (point-min))))`
`(define-key global-map "\C-x\C-n"`
  `'(lambda ()`
     `"Go to end of file"`
     `(interactive) (goto-char (point-max))))`
`(define-key global-map "\C-x\C-d"`
  `'(lambda ()`
     `"Switch to other (next to current) buffer"`
     `(interactive) (switch-to-buffer (other-buffer))))`
`(define-key global-map "\C-x\C-o" 'other-window)`
`(define-key global-map "\C-x\C-a" 'comment-region)`
`(define-key global-map "\C-x\C-e" 'uncomment-region)`
`(define-key global-map "\C-x\C-k"`
  `'(lambda ()`
     `"Kill current buffer"`
     `(interactive) (kill-buffer (current-buffer))))`
`(define-key global-map "\C-w" 'backward-kill-word) ;; Readjusting default binding of C-W`
`(define-key global-map "\C-r" 'kill-region) ;; Killing region comes here`

# Instant file visiting

## Uncomment following lines inside your '~/.emacs':

`(define-key global-map "\C-x\C-i" 'werewolf) ;; Call The Werewolf itself`
`(define-key global-map "\C-x\C-u"`
`'(lambda ()`
`"Kill current buffer and enter Werewolf"`
`(interactive) (kill-buffer (current-buffer)) (werewolf)))`

## Execute Emacs.
`Press Ctrl+X Ctrl+I. At this point you are supposed to be inside Werewolf. You'll see 2 file panels with files all around.`
`Travel over you file system using Ctrl+P (one file up), Ctrl+N (one file down), Alt+V (one page up), Ctrl+V (one page down), Ctrl+T (level up) and Ctrl+J (enter directory) keys.`
`There are multiple ways how Werewolf handles selected i-node.`
`Here's the way it is handled after pressing Ctrl+J, Ctrl+M or Alt+J:`
     `if there is a command typed in command line, the command in current directory of active panel is executed`
     `else if i-node is a directory, the directory is entered`
     `else if i-node is a file with name matching special pattern (for extension), corresponding command is executed`
     `else if i-node is a file with execution permissions, /bin/bash executing given file is invoked`
     `else the file is visited and the Werewolf buffer is buried`
`But there's difference in handling command execution:`
     `Ctrl+M ([Enter] does the same) executes command in background (the buffer of execution is not switched to). E.g. suites for mplayer some.avi`
     `Alt+J executes command in foreground (the buffer of execution is switched to). E.g., suites for ls -l`
     `Ctrl+J executes command in foreground and returns back Werewolf if execution buffer is active. After execution is finished Ctrl+X Ctrl+D will get you back to buffer where execution was done. E.g., suites for mplayer some.mp3`
`There two more keys to handle i-node:`
     `[F4] visits file ignoring possibilities to execute a command`
     `[F3] visits file in read-only mode ignoring possibilities to execute a command`
`Here's the function wich implements the behaviour if i-node is file (you may redefine for you needs):`

`(defun ww-enter-file (file)`
`"Enter file"`
`(let ((buffer-switch-mode (ww-get-buffer-switch-mode (this-command-keys))))`
`(cond ((string-match "\\.\\(mpe?g\\|mp4\\|divx\\|avi\\|mov\\|\`
`wmv\\|asf\\|mp[eg]\\|vob\\|ra?m\\|flv\\|mkv\\)$" file)`
`(ww-execute-command "mplayer" buffer-switch-mode (list file)))`
`((string-match "\\.\\(png\\|jpe?g\\|tiff?\\|bmp\\|tga\\|gif\\)$" file)`
`(ww-execute-command "gqview" buffer-switch-mode (list file)))`
`((string-match "\\.\\(ogg\\|wav\\|mp3\\)$" file)`
`(ww-execute-command "mplayer" buffer-switch-mode (list file)))`
`((file-executable-p file)`
`(ww-execute-command file buffer-switch-mode))`
`(t`
`(bury-buffer (current-buffer))`
`(find-file file))))`
`)`

`Note that burring Werewolf buffer is handy in the following case: you are editing file 'A', you invoke Werewolf, select file 'B' and now want to get back to 'A'. Simply use Ctrl+X Ctrl+D. You would get back to Werewolf buffer if it isn't buried.`
`That was boring, but you should learn this to get adventage of Werewolf.`
`Anyway, let's play more with this.`
`Inside Werewolf go to you home diectory and press Ctrl+X Ctrl+F, type in test-file-1, press Ctrl+J.`
`Write something to the file. Save file's contents.`
`Press Ctrl+X Ctrl+U to kill current buffer and invoke Werewolf at once.`
`Repeat previous step, but create file another-file-2 instead`
`Again you are inside Werewolf buffer. Press Ctrl+S to enter search mode. Type in test-f. You selector most surely came to test-file-1 (if not, type more). Press Ctrl+J to enter selected file.`
`You are still inside test-file-1 file. Press Ctrl+X Ctrl+I to invoke Werewolf. Press Ctrl+S to enter search mode. Type in ano. You selector most surely came to another-file-2 (if not, type more). Press Ctrl+J to enter selected file.`
`Type Ctrl+X Ctrl+D 15 times to switch to test-file-1 and back to another-file-2. This is wery helpfull when editing multiple interconnected files (e.g., source code files, docbook xml documents, etc.)`