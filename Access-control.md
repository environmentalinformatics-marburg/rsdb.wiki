RSDB manages access rights based on user account roles. Each user account possesses a list of named roles.

The special role `admin` allows any type of access. So, if an user account possesses the `admin` role, it is allowed everything.

Any user account possesses the role named of the user name.

RSDB layers have lists of roles (ACLs). If roles of an user account match on role of a layer, access is granted.

Layers have three types of role lists:

* **read** roles: Layer and contained data can be accessed but not modified. *(least access rights)*

* **modify** roles: In addition to **read** roles, data can be modified. *(more access rights)*

* **owner** roles: In addition to **modify** roles, lists of **read** and **modify** roles can be changed. *(more access rights)*

* ***admin** special role: In addition to **owner**, roles of list of **owner** roles can be changed.*  *(all access rights)*