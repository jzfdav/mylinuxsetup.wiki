# List of the common aliases I use
```
alias rm='rm -i'
alias l='exa -lh -s time'
alias ll='l'
alias ls='ls -ltrhG'
alias gl='grep -irls'
alias gn='grep -irns'
alias ping='ping -c 3'
alias grep='grep -i'
alias py='python3'
alias python='python3'
alias find=fd

alias path='echo -e ${PATH//:/\\n}'

# confirmation #
alias mv='mv -i'
alias cp='cp -iav'
alias ln='ln -i'

alias json="python -m json.tool"

alias jd-gui=java\ -jar\ /Users/sreenath/Downloads/software/jd-gui-1.6.6.jar

alias cat=bat

alias serve="python3 -m http.server"

# alias connect_without_entering_passwd="(sleep 3;echo username@email.com;sleep 3;echo $passwd ;sleep 3;echo hostname;sleep 3;) | telnet <IP>"
```