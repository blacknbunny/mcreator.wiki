### show help 
**Shows help menu for showing lists of (reverse shells, techniques, encode types)**
```
creator > show help

Shows :

show reverse_shells                       # Shows reverse_shells list
show techniques                           # Shows techniques that you can use with reverse_shells to bypass AV's
show encode_types                         # Shows Encode Types To Escape AV's
show help                                 # Shows help menu of commands


Sets :

set reverse_shell [powershell, python ..] # Sets Reverse Shell
set LHOST [ip]                            # Sets Local Host
set LPORT [port]                          # Sets Local Port
set encode [encode_type]                  # Sets Encode Type Of Reverse Shell

Others:

run                                       # Creates the encoded reverse_shell file if set options is right
exit                                      # Exits from the script

```