# ProtoUsers System
## Introduction
ProtoUsers System is Protogen Systems' first project, the plugin is intended to be used to handle the basic file management of user management, development started on the 23rd of May 2024.

### First Time Setup
When you import ProtoUsers for the first time it will create 1-2 directories.~
If this is your first time using a Protogen Systems product it will create the "ProtoSystems" directory, inside of that it will create the "Users" directory. This is where user data will be stored.

### User Data
By default, ProtoUsers stores 3 pieces of information for each user:
1. Username
2. Password
3. Permission Level

You can set the permission level as anything, this will not affect the plugin itself and is intended for your use.

# Usage
## Function Infomation
### Functions
`signup(user, password, perm)` - Takes 3 args to create a new user entry, new user entries will make their directory

`login(user, password)` - Takes a username and password to login to an already existing user

`perm(user)` - Returns the permission level of the entered user as a string

`configuser(user, item, newdata)` Change the data stored in an [item](https://github.com/MackenzieTheProto/Proto-Systems/wiki/ProtoUsers#items)

### Returns
| Code | Meaning |
| ---- | ---- |
| '1' | operation successful |
| '2' | 'user' already exists |

## Items
'items' are specific pieces of data linked to a user
| Item | Purposes |
| ---- | ---- |
| 'user' | Used to define a specific account on the system, each account has a unique 'user' to identify them |
| 'password' | A security feature, passwords are set by the end user. They are used to authenticate the person attempting to log in |
| 'perm' | A custom parameter for the developer to allow specific permissions to specific users |
 


