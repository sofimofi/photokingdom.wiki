This class helps to manage user login sessions.

## Constructor
### ResidentSessionManager(Context context)
This constructor receives a context.

```java
// In Activity
ResidentSessionManager sessionManager = new ResidentSessionManager(this);

// In Fragment
ResidentSessionManager sessionManager = new ResidentSessionManager(getContext());
```

## Methods
### *boolean* isLoggedIn()
This method returns **true** if the user is logge in the app.
Otherwise, it returns **false**.
```java
ResidentSessionManager sessionManager = new ResidentSessionManager(this);
if(manager.isLoggedIn()) {
    // Code for logged-in resident
}
```

### *Resident* getResident()
This method returns Resident for logged-in user.
```java
Resident resident;
ResidentSessionManager sessionManager = new ResidentSessionManager(this);
if(manager.isLoggedIn()) {
    resident = manager.getResident();
}
```

### loginResident(*Resident resident*)
This method makes passed resident is logged-in.
```java
Resident resident = new Resident("John", ...);
ResidentSessionManager sessionManager = new ResidentSessionManager(this);
resident.loginResident();
```

### logoutResident()
This method makes current resident is logged-out.
```java
// resident: current resident
ResidentSessionManager sessionManager = new ResidentSessionManager(this);
resident.logoutResident();
```