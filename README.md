# Day 3 — Users & Permissions

## Permission groups
- Owner — the user who created the file
- Group — a set of users sharing the same permissions
- Others — everyone else

## Permission types
- r (read) = 4 — can view the file
- w (write) = 2 — can modify the file
- x (execute) = 1 — can run the file as a program
- (-) = no permission

## Reading permissions (ls -l)
First character: d = directory, - = file
Then 3 sets of rwx: owner | group | others
Example: -rw-rw-r-- = file, owner can read/write, group can read/write, others read only = 664

## chmod — change permissions
sudo chmod 755 filename
- 7 = rwx (owner can do everything)
- 5 = r-x (group can read and execute, not write)
- 5 = r-x (others same as group)
755 is the most common permission for programs/scripts

## chown — change ownership
sudo chown username filename — change owner
sudo chown username:groupname filename — change owner and group

## Key lesson
chown = WHO owns it
chmod = WHAT they can do with it

## Sudo timestamp
- First sudo command asks for password
- Remembers it for 15 minutes
- Any sudo within that window runs without asking again
- After 15 min of inactivity it forgets → asks again next time
- Security feature: protects unattended terminals
