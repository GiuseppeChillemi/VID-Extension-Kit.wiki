Todo:

* Extract Dialogs (Ongoing)
* Extract Basic set-get-reset functions and variants
* Describe how are they are extended and the contexts found in the source
* Extract and descrive View, unview, make-windows, etc.
* Comment code


**## Dialogs:**

* `request-dir` func [/file where /title ttl] [request any [ttl "Get Directory"] 'layout-dir where 'use-cancel] 
* `request-color` func [value /title ttl] [request any [ttl "Get Color"] 'layout-color value 'use-cancel] 
* `request-user` func [user pass /title ttl] [request any [ttl "Enter User & Pass"] 'layout-user reduce [user pass] 'use-cancel] 
* `request-pass` func [value /title ttl] [request any [ttl "Enter Password"] 'layout-pass value 'use-cancel] 
* `request-date` func [/date value /title ttl] [request any [ttl "Enter Date"] 'layout-date any [value now/date] 'use-cancel] 
* `request-download` func [urls /title ttl] [request any [ttl "Downloading..."] either block? urls ['layout-downloads] ['layout-download] urls 'cancel] 
* `request-value` func [value /title ttl] [request any [ttl "Enter Value"] 'layout-value value 'use-cancel] 
* `request-text` func [value /title ttl] [request any [ttl "Enter Text"] 'layout-text value 'use-cancel] 
* `request-rename` func [value /title ttl] [request any [ttl "Enter New Name"] 'layout-rename value 'use-cancel] 
* `request-email` func [target subject text /title ttl] [request any [ttl "Send Email"] 'layout-email reduce [target subject text] 'send-cancel] 
* `request-message` func [target text /title ttl] [request any [ttl "Send Message"] 'layout-message reduce [target text] 'send-cancel] 
* `request-item` func [data /title ttl] [request any [ttl "Select One Item"] 'layout-list data 'use-cancel] 
* `request-items` func [data /title ttl] [request any [ttl "Select Item(s)"] 'layout-lists data 'use-cancel] 
* `request-find` func [src /title ttl] [request any [ttl "Search for Text"] 'layout-find data 'use-cancel] 
* `request-replace` func [src repl /title ttl] [request any [ttl "Search and Replace Text"] 'layout-replace reduce [src repl] 'use-cancel] 
* `question` func [str /buttons btns /title ttl] [request any [ttl "Question"] 'layout-question str any [btns 'yes-no]] 
* `important-question` func [str /buttons btns /title ttl] [request any [ttl "Question"] 'layout-warning str any [btns 'yes-no]] 
* `notify` func [str /title ttl] [request any [ttl "Notification"] 'layout-notify str 'close] 
* `alert` func [str /title ttl] [request any [ttl "Alert"] 'layout-alert str 'close] 
* `warn` func [str /title ttl] [request any [ttl "Warning"] 'layout-warning str 'close] 
* `about-program` func [/title ttl] [request any [ttl "About Program"] 'layout-about none 'close] 


`dir-path: %. `

`_filter-list_`
`[["*"] ["*.r" "*.reb" "*.rip"] ["*.txt"] ["*.jpg" "*.gif" "*.bmp" "*.png"]] `

`request-file` func [
            {Requests a file using a popup list of files and directories.} 
            /title "Change heading on request." 
            title-text "Title text of request" 
            button-text "Button text for selection" 
            /file name "Default file name or block of file names" 
            /filter filt "Filter or block of filters" 
            /keep "Keep previous settings and results" 
            /only "Return only a single file, not a block." 
            /path "Return absolute path followed by relative files." 
            /save "Request file for saving, otherwise loading." 
            /local where data filt-names filt-values

