`Usage:`
`drag_window [current] [tl|tr|br|bl] [w number] [h number] [id number] [wfac number] [margin number] [marginh number] [targetclass word] [checkSystem]`
               `\`-~-> drags the selected window to the current workspace until script is terminated (front-mini-media-player)`

           `current : defaults to false, automatically selects the currently focused window (useful when used with a hotkey)`

     `[tl|tr|br|bl] : defaults to tr, top-left, top-right, bottom-right, bottom-left alignment`

        `[w number] : defaults to false, width in percentage of total screen width`

        `[h number] : defaults to false, height in relation to windows with (eg. use w 16 h 9 to set a 16:9 ratio, use in conjunction with [wfac] for best effect)`

       `[id number] : defaults to false, pass a window-id to select a window (instead of click select, or current window)`

     `[wfac number] : defaults to 1, scale the window-size by that factor`

   `[margin number] : defaults to 50, how far away from the screen-border`

  `[marginh number] : defaults to $margin, how far away from the screen-border horizontally`
                   `\`-> when not specified same as $margin, when specified $margin is for vertical margin`

`[targetclass word] : defaults to floating, the window-class to be set as floating-active (useful for making it transparent, etc.)`

           `[evade] : defaults to false, when activated the window will evade the mouse quadrant of the screen, to click the window, focus it (via keyboard-focus-floating?)`

     `[checkSystem] : checks the system for executables and provides pipeable installation instructions`
