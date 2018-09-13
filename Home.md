![.png](C:\Users\Hp\Pictures\Screenshots)![.png](C:\Users\Hp\Pictures\Screenshots)
Welcome to the unix-and-shell-programming-16cs33 wiki!
commond name:fuser,fuser-M,fuser-w,fuser-n,fuser-s,fuser-u.
commond description:The fuser commond is a very smart unix utility used to find which process is using a file,a directory or 
                    a socket.It also gives information about the user owning the process and the type of access.The fuser 
                    tool displays the process id(PID) of every process using the specified files or file systems.
  
commond with options 
      -M,--ismountpoint
           Request will be fulfilled only if NAME specifies a mountpoint.This is an invaluable seatbelt which prevents you from killing  the machine if NAME happens to not be a filesystem.
      -n space
Select a different name space. The name spaces file (file names, the default), udp (local UDP ports), and tcp (local TCP ports) are supported. For ports, either the port number or the symbolic name can be specified. If there is no ambiguity, the shortcut notation name/Ispace (e.g. 80/tcp ) can be used.
   -s
Silent operation. -u and -v are ignored in this mode. -a must not be used with -s.

-signal
Use the specified signal instead of SIGKILL when killing processes. Signals can be specified either by name (e.g. -HUP) or by number (e.g. -1). This option is silently ignored if the -k option is not used.
-u
Append the user name of the process owner to each PID.