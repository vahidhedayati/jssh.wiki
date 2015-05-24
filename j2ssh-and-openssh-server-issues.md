
Try to connect and tail your log files, you should see something like this:
```bash
tail -f /var/log/auth.log
May 23 22:11:00 HOST sshd[31635]: pam_unix(sshd:session): session opened for user mx1 by (uid=0)
May 23 22:11:00 HOST systemd-logind[667]: New session 4 of user me.
May 23 22:11:03 HOST sshd[31675]: Received disconnect from 127.0.0.1: 11: disconnected by user
May 23 22:11:03 HOST sshd[31635]: pam_unix(sshd:session): session closed for user me
May 23 22:11:03 HOST systemd-logind[667]: Removed session 4.
May 23 22:11:08 HOST sshd[31703]: fatal: no matching cipher found: client blowfish-cbc,3des-cbc server aes128-ctr,aes192-ctr,aes256-ctr,aes128-gcm@openssh.com,aes256-gcm@openssh.com,chacha20-poly1305@openssh.com [preauth]
```

Add this line to your /etc/ssh/sshd_config
```bash
	Ciphers 3des-cbc,blowfish-cbc,cast128-cbc,arcfour,arcfour128,arcfour256,aes128-cbc,aes192-cbc,aes256-cbc,rijndael-cbc@lysator.liu.se,aes128-ctr,aes192-ctr,aes256-ctr,aes128-gcm@openssh.com,aes256-gcm@openssh.com,chacha20-poly1305@openssh.com
```

Restart ssh - try again and tail auth.log, you will see:
```bash
tail -f /var/log/auth.log
May 23 22:18:21 HOST sudo: pam_unix(sudo:session): session opened for user root by me(uid=0)
May 23 22:18:35 HOST polkitd(authority=local): Registered Authentication Agent for unix-process:2013:197419 (system bus name :1.86 [/usr/bin/pkttyagent --notify-fd 5 --fallback], object path /org/freedesktop/PolicyKit1/AuthenticationAgent, locale en_GB.UTF-8)
May 23 22:18:35 HOST sshd[31453]: Received signal 15; terminating.
May 23 22:18:35 HOST polkitd(authority=local): Unregistered Authentication Agent for unix-process:2013:197419 (system bus name :1.86, object path /org/freedesktop/PolicyKit1/AuthenticationAgent, locale en_GB.UTF-8) (disconnected from bus)
May 23 22:18:36 HOST polkitd(authority=local): Registered Authentication Agent for unix-process:2134:197497 (system bus name :1.87 [/usr/bin/pkttyagent --notify-fd 5 --fallback], object path /org/freedesktop/PolicyKit1/AuthenticationAgent, locale en_GB.UTF-8)
```

Now edit /etc/ssh/sshd_config add and restart:
```bash
KexAlgorithms diffie-hellman-group1-sha1,diffie-hellman-group14-sha1,diffie-hellman-group-exchange-sha1,diffie-hellman-group-exchange-sha256
```

It should now work.. 


I have a longer Kex and some Macs, I had originally been experimenting with, might come in handy if above does not work for someone else:

```bash
#KexAlgorithms diffie-hellman-group14-sha1,diffie-hellman-group14-sha224@ssh.com
#,diffie-hellman-group16-sha384@ssh.com,diffie-hellman-group16-sha512@ssh.com,diffie-hellman-group18-sha512@ssh.com,diffie-hellman-group-exchange-sha1,diffie-hellman-group-exchange-sha256,diffie-hellman-group-exchange-sha224@ssh.com,diffie-hellman-group-exchange-sha384@ssh.com,diffie-hellman-group-exchange-sha512@ssh.com
#KexAlgorithms diffie-hellman-group-exchange-sha1,diffie-hellman-group1-sha1,curve25519-sha256@libssh.org
#MACs hmac-md5,hmac-md5-96
#HostKeyAlgorithms ssh-dss,ssh-rsa
#,ssh-dss-sha224@ssh.com,ssh-dss-sha256,ssh-dss-sha384,ssh-dss-sha512@ssh.com,ssh-rsa,ssh-rsa-sha224@ssh.com,ssh-rsa-sha256@ssh.com,ssh-rsa-sha384@ssh.com,ssh-rsa-sha512@ssh.com,x509v3-sign-dss,x509v3-sign-dss-sha224@ssh.com,x509v3-sign-dss-sha256@ssh.com,x509v3-sign-dss-sha384@ssh.com,x509v3-sign-dss-sha512@ssh.com,x509v3-sign-rsa,x509v3-sign-rsa-sha224@ssh.com,x509v3-sign-rsa-sha256@ssh.com,x509v3-sign-rsa-sha384@ssh.com,x509v3-sign-rsa-sha512@ssh.com
```

[useful link for ciphers](http://mgalgs.github.io/2014/10/22/enable-arcfour-and-other-fast-ciphers-on-recent-versions-of-openssh.html)