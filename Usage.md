Congratulations, If you set that up successfully, you're a boss. Although there is an example [client](https://github.com/santomet/OpenSupportTool-client), it needs to have some basic structure prepared to make it work. Currently, the client does not support user and access management.

Luckily, the API is written in the great FastAPI, which means that you can access **interactive docs** at `https://servicehost:port/docs`. This lets you test the full potential of Open Support Tool API.

# How it works
There are some restrictions that limit the possibility to do something really stupid. Take this as a guideline of how to use it properly:
## Users
There are only two types of **users**: admins and non-admins. While admins can see and edit basically everything, non-admins first need to be in one or more User groups to see anything. Apparently, the number of admins should be very small (ideally one) and the person responsible should always use a non-admin account if admin privileges are not required.

A **user group** is a group that has certain levels of access to certain directories while the rule of "only one way of access" is enforced. That means a user group can never have two accesses to folders with any depth of parent-child relationship. If the access is to be added for a subdirectory of an already accessible directory, this query will result in an error. If the access is to be added for a top-level directory, all accesses to a child directories are removed. This way, an admin should never lose the track of accesses.

> Typically, you would want to create user groups according to the level of trust and need-to-knows. For example, **support** (having access to customer's machines), **developers** (having access only to the lab and test machines), and possibly **restricted** for specially-trained personnel (having access to very important machines). If you trust someone enough, you can add them to all of these groups, the point is that as an administrator, you always know who has access where. Simply and clearly. You can also have a special directory **admins only** so you know where to find the machines that should only be visible to you.

## Machines and directories
Machines are organized in directories and subdirectories - you should always organize them in a way that the importance is at the top level.
> For example, if you want to have internal (company, lab, etc.) and external (customers) machines in the same system and you need a totally different set of people to have the respective accesses, you should first create two top-level directories. If there are critical customers with special requirements, you can create a third directory. This way the user groups accesses to them can be set more clearly.

# First Steps
As usual, after you first run the API and the database is created, a default user with credentials admin:admin is ready. Of course, you should change the password immediately. 