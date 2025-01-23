Internet default port for **HTTP** is **port 80** and default port for **HTTPS** is **port 443**. In a web browser you do not need to type the port nummbers when that default ports are used.

Binding to low port numbers like **port 80** and **port 443** is allowed for root or sudo users only. You would need to run RSDB as root or sudo.  
**You should run RSDB as normal user, never as root or sudo**.

## Port forwarding
To use port **port 80** and **port 443** in RSDB you may create internal port forwarding:  
**port 80** (public HTTP port) to --> **port 8080** (internal RSDB HTTP port)  
**port 443** (public HTTPS port) to --> **port 8443** (internal RSDB HTTPS port)  