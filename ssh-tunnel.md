### ssh port forward
- ssh -D 1080 -i /Users/felix/OProject/sshkeybundle/privateKey -C -N opc@140.238.6.13

>note to understand all options for ssh simply type man ssh in a new terminal window. The options used above -D binds the port to the IP, -C compresses the data, -N will not execute commands in the tunnel which is very useful for forwarding other application data through the tunnel.

### HostB:15210->HostC:1521
- ssh -g -f -N -L 15210:HostC:1521 user@HostC
- ssh -i rsa_key_hisense_crm -g -f -N -L 15001:10.0.11.5:1521 opc@10.0.11.5


### Reference Link
- https://blog.csdn.net/wxqee/article/details/49234595