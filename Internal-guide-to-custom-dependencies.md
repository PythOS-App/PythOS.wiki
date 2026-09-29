## Main System Dependency (`sysdeps.py`)
### `stopCode(errorcode, origin, description)`
`stopCode` allows the system to print and log a stylised error. The following arguments can be passed:
- `errorcode`: A unique error code to identify the error.
- `origin`: The name of the app or system process where the error originated
- `description`: A description of what the error means.
> [!TIP]
> It is best practice to pass the error into the `description` as it allows the user to debug the problem easily.

### `SysKey`
`SysKey` is a Python `class` which allows the names of certain keys to change depending on the system (eg. Ctrl vs. Cmd). 

There are two objects: 
- GO: `Enter` on Windows/Linux but `Return` on MacOS, to

## Fancy Text Dependency (`ftxtdeps.py`)



## App Dependency (`appdeps.py`)


## Log Dependency (`logdeps.py`)