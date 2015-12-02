Welcome to the vimnotes wiki! Generic notes on my Vim usage. Will organise more as necessary.

**Shortcuts**  
`di"` delete inside quotes (also use other symbols {'( etc)  
`ci"` change inside quotes - as above but leaves you in insert mode  
`da"` delete including quotes  
`ya"` yank including quotes  
`^` start of line  
`$` end of line  
`gqq` split line on spaces  
`shift-j` combine line and next  

**get current filename**
`:echo @%`

**To highlight all search matches, set the following option:**
`:set hlsearch`

**Match any characters in a search string**
`$crud->set_subject('.*'); ` finds `$crud->set_subject('<any characters here>');`

**Search and append a new line after**
& appends after found search
`:%s#<search term>#&\r\t\t<new code>#g`

**Search and replace to find eg -s pE4ja+MbkFYtff2HysrEre+mu+kckKEuKi1Y1Jpp (aws secret key) and replace with -s \<secret\>**
`:%s/\-s [+/\a-zA-Z0-9]\+/-s <secret>/gc`

**mkdir for current file when parent dirs don't exist**
`:!mkdir -p %:h`

**convert tabs to 2 spaces by these commands** `:set tabstop=2 expandtab` and then `:retab`

**Replace Underscore_strings with Title Case Strings**
- Remaps the + to find words with underscores in:
`:nnoremap + /\w\+_<CR>`
- Remaps _ to macro through the word (using keyboard commands) and replace underscores with spaces and Capitalise the following word.  
`:nnoremap _ ~f_xi<Space><Esc>l~f_xi<Space><Esc>l~f_xi<Space><Esc>l~f_xi<Space><Esc>`

**To insert time-stamp in a file**
Exit from edit mode and type:
`:r! date`

**Insert before block**
* Ctrl-v for visual block mode
* select block 
* shift-i for blcok insert
* type insert text
* esc from insert mode
* text will be inserted

**vimdiff**
colourised diff in vim:
vimdiff file1 file2 