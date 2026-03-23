# Joining to a Domain
Not gonna lie, this is _soooo_ much easier to do via [Cockpit](https://cockpit-project.org). Fedora-distro boxes generally have this installed by default. Assuming you can log in to cockpit, go the "Overview" page and click "Join Domain" under the Configuration section. It will likely prompt to install some domain-specific packages and after that it should automatically find the domain assuming there is, in fact, a domain on the same network as the machine. 

When joining the domain, the key is that the Domain Admin-level user must have a domain FQDN (e.g., `"domainadmin@ad.somewhere.org"`). 

# Restricting Access to users of a particular security group
Create the appropriate security group in AD and add whatever users you want to have access to the Linux machine (for example, given this particular project, the SG is called `DeepHarbor`. 

As `root`, edit `/etc/sssd/sssd.conf` and look for `access_provided = ad`. Change that to:
```
access_provider = simple
simple_allow_groups = DeepHarbor
```
You can restart sssd with `systemctl restart sssd` but I've found it's better to restart the machine so all the various settings take effect.

# Users
In the Active Directory Users & Computers app (on Windows), add the users who should have access to the box to the SG mentioned above.
## HERE IS THE IMPORTANT PART
The users won't be able to log in because later versions of Linux do not support RC4. Therefore for each user who is going to have access to the Linux box, do the following (all in the Users & Computers app - can be done in other ways but that's left as an exercise to the reader):
1. Right-click on the user and choose "Properties"
2. Click the "Account" tab, and under "Account options" enable "This account supports Kerberos AES 128/256 bit encryption." (there will be two options, ensure _both_ are enabled).
3. THE PASSWORD MUST BE REENTERED. This is to rekey it for the new encryption options. Have the user nearby and let them enter their new password in the 'reset password' dialog box.

## Logging onto the linux box
The user can now log onto the box via ssh like:
`ssh <user login name as it shows up in the Account tab>@IP of box/DNS name of the box`
for example: `ssh foo@example.org@myadlinuxbox`

* * *
The user is now able to log onto the box and can be assigned whatever groups they should be a member of (e.g., "docker") via `usermod` by an account on the Linux box that has `sudo` rights.