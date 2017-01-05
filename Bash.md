`Ctrl-a` Move to the start of the line.  
`Ctrl-e` Move to the end of the line.  
`Meta-f` Move forward a word.  
`Meta-b` Move backward a word (Meta must be enabled as Left Alt in mac terminal/iterm)  
`Ctrl-w` Delete word back  
`Ctrl-u` Delete from here to   
`Ctrl-_` Undo the last thing that you did. You can undo all the way back to an empty line.  
`Ctrl-l` Clear the screen, reprinting the current line at the top.  
`cd -` Back to previous directory  

**history commands**  
`!mysql:p` - search history for last commnad starting mysql and print it. Up arrow then repeats it.  
`!$` use end of previous command option with new command e.g. `grep -r test compliance.log; vi !$ gives vi compliance.log`  
`!^` use previous arguments e.g. `grep -r test compliance.log; vi !^ gives vi -r`  
See also http://samrowe.com/wordpress/advancing-in-the-bash-shell/  

To edit a file being viewed with less pager, press v. You will have the file for edit under $EDITOR:  

**grep**  
`-v` exclude  
`-A x/-B x/-C x` show x lines after/before/before & after  

**20 largest files on disk**  
`sudo du / -h | sort -hr | head -20`  

**Repeat command**  
`watch -n <no of seconds> <command>`  
use `--differences` to get visual cues of changes in output  

**hiera / eyaml**   
edit file  
`eyaml edit -n gpg <filename>.yaml`  
encrypt string  
`eyaml encrypt -n gpg  -s <string> --gpg-always-trust --gpg-recipients-file path_to_recipient_file`  

**gpg**  
`gpg -e --trust-model always -r <recipient name> <filename>`  
`gpg -d <filename> > <decrypted filename>`  
`gpg --fingerprint | grep -A1 fing | sed -e '/^--$/d' -e 's/Key fingerprint =//g' -e 's/ *//g' -e ':a' -e 'N' -e 's/\nuid/ \# /g' | tr -s '  '` (gets fingerprints without spaces for use in recipients file  

**ssh**  
`-o StrictHostKeyChecking=no`  

**trim string by delimiter**

    mytext="xAxBxAxBx"
    echo ${mytext#*A}    # will print: xBxAxBx
    echo ${mytext##*A}   # will print: xBx
    echo ${mytext%B*}    # will print: xAxBxAx
    echo ${mytext%%B*}   # will print: xAx
    echo ${mytext%%C*}   # will print: xAxBxAxBx