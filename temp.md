**g-Vault**

**Secure your environment**

**Security that’s hard to hack even if you are hacked.**

**Summary:**

g-Vault allows seamless secure access to any recognised system such as Postgres, mySQL, REDIS or **any **UNIX subsystem you may already be leveraging within your infrastructure. In-addition, it seamlessly secures any sensitive data such as backups, files or documents.

There are commercial systems that say they do this, or say they do that however g-Vault will deliver you an unparalleled level of security whilst being easy to set-up, easy to slot into your existing system and is seamlessly integrated and self-contained. 

g-Vault starts from the premise that the bad actor has already:



1. Compromised your entire system with ‘root’ access.
2. Performed a block by block data dump of all connected drives to an off-site location for their off-line hack analysis.

Security must start here as this is the only thing you control. Security on the basis that your server is secured from unauthorised external access is all well and good until the next undiscovered remote compromise BIND, sendmail, apache, netfilter or logging bug when all of a sudden you can be. And let’s not forget insider trading, there’s good money to be made by simply running a command on an internal server from one of many hacking groups.

You see, many companies don’t properly secure their servers due to legacy software and systems… modern day “security solutions” tend to want to take over your entire security-verse and don’t work well in a standalone legacy environment. They are complicated, often expensive to implement and in a bid to deliver your value for money, do a lot of stuff you don’t need!

g-Vault addresses these concerns albeit in a simple way, so if you care about your server security, then implement a g-Vault!

g-Vault is an authenticated encryption framework utilising the world’s most technically advanced peer reviewed cryptography. g-Vault delivers unbreakable encryption using modern standards with intelligent delivery. g-Vault encrypts your sensitive data such as files, backups and documents on modern UNIX based systems. It has an existing PERL library with a PYTHON library to follow allowing developers to utilise it within their own code and additionally features a set of relevant command-line tools for system administrators.



* Seamless UNIX based command line encryption
* It has a small memory footprint of &lt;10 MB
* It’s fast. 
* Apart from fast, it’s like super ducking secure

g-Vault allows access to familiar systems without the requirement to store or remember secrets and has been designed with the philosophy that you’re already hacked yet your critical data is nevertheless secured. 

g-Vault is free and open source. g-Vault is simple and transparent; it does not require the use of any external providers who themselves may be subjected to infiltration, it’s self contained, does not require Internet access and can work in a distributed or stand-alone environment as per your requirement. 

g-Vault supports multiple vaults with a process based inheritance model compatible with *NIX namespaces. A substantive amount of data breaches occur during non-interactive process authentication; the bane of system admins and the boon of bad actors. g-Vault supports secure authenticated non-interactive process authentication that is **not **vulnerable to bad actors.

**What is a g-Vault?**

Anything and everything that’s en/de/crypted utilises a g-Vault. You may have as many vaults on your system as you desire or require. g-Vault manages all vaults for you in a seamless and transparent manner. Neither you, g-Vault or the operating system knows any of your secrets. Vaults are automatically generated and the addition of your own secrets into a g-Vault is not supported by design.

**g-Vault** features in-memory session key encryption ensuring a crash dump or bad actor in-memory analysis does not contain sensitive information. 

**g-Vaults **have **names**, for example:


    _‘credit-cards’,  ‘backups’,  ‘sql’,  ‘user_personal’,  ‘passwords’ or  ‘accounts’._

**Every g-Vault consists of:  _(97,360 bytes)_**



* 256 x crypto-secure 32-byte unique KEY secrets
* 256 x crypto-secure 16-byte unique IV’s
* 256 x crypto-secure 32-byte unique HMAC secrets
* 256 x crypto-secure 32-byte unique HKDF derivative
*   64 x user accessible 32-byte unique secret KEYS

**Every g-Vault utilises a user unique configuration file of:**



* 32 x crypto-secure 48-byte unique PEPPER secrets

**Every g-Vault is secured via a unique MASTER SECRET which, amongst others, consists of:**



* True layered encryption using dual algorithmic significantly differing cryptography and not simply double encrypted
*   2 x 64-bytes of non-interactive external defined data
*   1 x 64-bytes of interactive external user defined data
* 20 x 48-bytes of unique cryptographically secure PEPPER data
*   1 x 64-byte MCF encrypted UNIX shadow file entry 
*   2 x 16-byte HMAC authenticated secrets

**The g-Vault daemon:**

**RAINBOW tables:**

It’s a good idea to utilise the _ghash _command as opposed to say _sha512sum_ as g-Vault is **invulnerable **to rainbow tables.

_ghash _takes a vault name so in-addition to being _invulnerable _to rainbow tables it should be noted that utilising a different gVault will deliver a different hash. Of course, the same data utilising the same gVault will always return a static hash. If you always wish to secure a static result regardless of anything then please use existing tools such as _sha512sum_ .

g-Vault’s are dual layer encrypted, this is dual encryption done “right” and not simply double encrypted. 

A g-Vault is a single file, typically, though not necessarily stored at:


```
~/.<g_vault_name>.gvault
	/home/root/.credit_cards.gvault
	/home/user/.passwords.gvault
```


g-Vault’s are encrypted with your g-Vault master key and therefore feature encrypt-then-MAC in-addition to layered dual encryption as opposed to being simply double encrypted. _(double encryption done right)._

**A master password consists of: _ (240 bytes)_**



* Outer encryption layer: 
    * 32 byte secret, 
    * 16 byte IV, 
    * 16 byte MAC
* Inner encryption layer: 
    * 32 byte secret, 
    * 16 byte IV, 
    * 16 byte MAC



**What is a g-Vault?**

 which is not vulnerable to

 supporting non-interactive process authentication. 

 often the bane of system administrators and the conversely the boon of a bad actor and is where a substantive amount of data breaches occur.

where many data breaches occur.

 in-addition to 

A g-Vault is a collection of 256 x cryptographically secure 32 byte binary secrets with a 16 byte binary IV.

g-Vault is seamless and doesn’t require off-site API’s or external resources which may or may not be available. 

so everything is locally stored 

 It doesn’t use API’s or off-site resources and is instead a simple script wi

g-Vault is an encryption framework utilising the world’s most technically 

The g-Vault Secret Service daemon 

**Requirements:**

perl v5.20.

**_What if you were hacked but it didn’t matter?_**

**_What if you were hacked but your customer data was still secure?_**

We don’t store your password.

We encrypt the vault with authenticated encryption using your password.

The vault stores your passwords.

**Process ID level authentication**

**What’s in a cryptographically-secure pseudorandom g-Vault?**

	256 x 32 byte binary secrets

	256 x 16 byte binary initialisation vectors (IV)

	256 x 32 byte HMAC authenticated encryption secrets

	  64 x 32 byte user available secrets

**g-Vault variable length data-chunk consisting of:**



* Cryptographically secure pseudorandom number generation using Fortuna (PRNG) throughout the entire framework.
* A 15 byte encrypt-then-MAC RFC 7693 header derived from a 32 byte cryptographically-secure secret using BLAKE2b ISO/IEC 19772:2009.
* One of 256 x crypto-secure unique 32 bytes secrets with a 16 byte IV.
* Block cipher mode CBC encryption utilising the maximum rounds the cipher can support from an AES finalist candidate algorithm, specifically AES, RC6, Two-Fish or Serpent ciphers.
* 16 bytes of cryptographically-secure random binary.
* Argon2id RFC 9106 integrated password hashing.

**g-Vault:**

You may create as many g-Vault’s as you like, for many, a single vault will be enough however if you are encrypting data from multiple sources or inserting encrypted data into multiple sources then you could create a vault for that.

**g-Vault example names and uses:**

  ‘tokens’ 	- Encrypted API tokens you release to API users

  ‘sql_data’	- SQL database fields such as credit cards, addresses or email. etc.     

  ‘backups’	- Backup vault.

  ‘cookies’	- Cookie encryption vault.

  ‘file_data’	- ..etc..

**Every g-Vault consists of 256 x “_secrets_”:**

A “_secret_” is a cryptographically-secure unique pseudo random encryption key. 

A “_secret_” consists of 32 bytes of raw crypto-secure binary with an initialisation vector of 16 x binary crypto-secure bytes.

Each g-Vault _secret _is linked to one of the world’s most secure encryption algorithms at maximum rounds:



1. (AES), Advanced Encryption Standard, 14 rounds.
2. (RC6), Rivest Cipher 6, 20 rounds. 
3. Serpent, 32 rounds.
4. TwoFish, 16 rounds.

**Authenticated Encryption:**

g-Crypt delivers seamless authenticated encryption. 

A HMAC signature is derived from a unique 32 byte secret linked to every secret.

**The Master Password:**

All g-Vaults are secured with a master password which is always**_ 240 bytes_** long and stored within your ENVironment. 

**g-Password:**

For data structures or SQL, it’s always **_112 bytes long _**in RAW binary format.

**g-Crypt PEPPER file:**

In cryptography, everything should have a pepper.

**The gVault Secret File:**

The _gVault secret file_ is where **ALL PASSWORDS** are stored.

The _gVault secret file_ is irrelevant.

It is unhackable.

It is impervious.

So don’t think to protect the file where all your **SECRETS **reside.

**What an IDIOT!**

The secret file consists of multiple sources:

  ENV{....} 					- Master password.

  ~/.name_of_vault.gvault		- Actual gVault data file

  g_vault	(system_user)		- from /etc/passwd   

  /etc/gVault.conf 				- PEPPER file

  _gv_**_gVaultname_**_="a secret key or word or name or number or hex or  …"

  _gv_                     ="a secret key or word or name or number or hex or  …"

The PEPPER file is configured with the following:

   /etc/gvault.sh

We want a system that cannot be hacked.

So we need to load something at server-run-time if possible.

Like the words “fly away today”.

That process runs… and it is part of the secret for o

**BENCHMARKING:**

gVault is very fast mainly thanks to the excellent XCrypt library and the fact that it’s all very simple under the hood. As it randomly uses up to 4 different algorithms with 256 secrets then the actual benchmarking may differ depending on the actual algorithms it chooses.

For instance, TwoFish is extremely secure but also very slow. As an example, AES and RC6 are approximately 50% faster than TwoFish and around 25% faster than Serpent. RC6 and AES are roughly equivalent to each other.

**Configuring the BASH .rc:**


```
HISTCONTROL=ignorespace:ignoredups

curl -s https://api.iplocation.net/?ip=`curl -s 'https://api.ipify.org?format=text'` | json_pp | grep isp
```




**Session Secret:**

This is useful to have gVault create a custom session encryption token for you which is then used in all communication with the gVault daemon. The daemon communicates over an UNIX SOCKET which is in itself very difficult to intercept however not impossible. 

All data is encrypted using a binary TwoFish secret by default using a formula based on 22 x fields of the construct as defined in the LINUX kernel` fs/proc/array.c `which delivers a cryptographically unique secret and IV with every message regardless.

 

So now, after all super hacked, they need to intercept PID creation in-addition to network traffic in real-time. Recording network traffic becomes irrelevant. Analysis of network traffic becomes irrelevant unless the bad actor has created a hook into the kernel recording PID data which can only then be analysed off-site. 

A session secret however adds additional pepper data into the custom session encryption token so now the bad actor must now hijack your active and existing SSH session _(in-addition to real-time traffic analysis and real-time PID decoding) _which as far as I know is impossible. As every session is different and the gVault supports any number of sessions then simply hacking your account or logging in to check ENV fails. This is as secure as I think is actually possible given absolute security is never possible.

So it gives us the password… and the secret… and then we send an ID which checks it… but basically the response is to give us the actual thing man!




```
[client]

## always matches.
password="_gvault_secret_"

## only matches secret 1
password="_gvault_secret1_"

## Some application specific options..
MAX_SIZE    = 10; # or/ 
SOME_OPTION = 20

## only matches secret 24
password="_gvault_secret24_"
```


**Authorising Applications and PIDS:**

g-Vault supports the authentication of both applications and processes to a gVault without credentials if required. This is very useful for crond based tasks which require encryption and decryption however can be used for many other tasks.

The highly recommended and most secure approach is to secure both at PID and at APPLICATION level.

For instance:


```
pid =>  /usr/bin/crond
   	exe => /usr/local/bin/backup_system.sh
```


Here the user process “backup_system.sh” if executed from “crond” will have vault authentication therefore allowing encrypted backup tasks without credential authorisation.

Any process using this authentication must set the following ENV:


```
_gv_cmd=1
```


This is because the gVault will then need to search the entire ENV for any connected vaults so it won’t do this without this being set… the above is basically a time-saver… it checks only this ENV{`_gv_cmd`} and if set then it proceeds to search for any more.

A typical authentication looks something like this:


```
_gv_cmd_c87b207956fe1e3d5717489c3c27c5826e0be1a9918988a8d42b784041d1a20a3927a796aa9502e0fa12f8913ce3938ac31de4aaa28f1cdd7de7437fa9a0a817=1
```


This allows a process or PID to be authenticated for multiple vaults.


```
THINGS TO WATCH OUT FOR:
```


If there is a global readable /etc/gVault.conf file and you haven’t created your own personal gVault configuration in ~/etc/gVault.conf yet – then when creating a new g-Vault it will try to use the global file and it will fail as it wasn’t created by you. It is possible to set-up all users to utilise a global configuration file so if it’s readable then g-Vault looks here first. You may not want this, so the the solution is either:



1. Make the global configuration file accessible only to those users who use it with file based permissions.
2. When creating a vault for the first time, use option **-ch** rather than **-c**.   **-ch** creates a config in your HOME directory.

uthorises a running process to utilise a g-Vault that you’re authenticated with. Useful to allow cron or other scripts requiring non-interacti


```
COMMON

Q) Can I globally authorise "gencrypt" and "gdecrypt" to work without authentication for a specific vault?

A) Yes, you can use,   

gvault -v test -p 1 -e /usr/local/bin/gencrypt -n /home/xyz/.name.gvault

gvault
        -v <vault_name>
        -p <process_id>
        -e <executable>
        -n <named argument>

-n. Here, the "named argument" is actually the path of the gVault.

-p 1. Specifying a process of 1 is "initd" so every single UNIX process comes off this and therefore this will always authenticate.

-e. Specifying the actual "gencrypt" executable authorised this.

TAR:
tar -czf - /usr/local/bin | gencrypt test >/tmp/usr_local_bin.tzg

cat /tmp/usr_local_bin.tzg | gdecrypt test | tar -tz

SPERM is nature's compression algorithm.

We are the culture already.

A pattern, a machine that is affected by externals.
```


Double encryption with g-Vault is a bit different.

You see, it selects from 1 of 256 different crypto combinations and then each subsequent packet is encrypted with a different algorithm based on data not contained within the original encryption… and if you dual encrypt then you again start off from one of 256 combinations so you are like what the fucking fuck fuck man.



**Examples:**


```
 /usr/local/bin/gvault
    -c  <gVault_name>                    Creates a gVault
    -v  <gVault_name or full_file_path>  Loads a gVault
    -d  <destination_directory>          Specifies a creation destination (use with -c)
    -p  <PID or process_name>            Authorises a RUNNING PID to utilise your credentials
    -e  <full_file_path>                 Authorises an EXECUTABLE to utilise your credentials
    -n  <give_your_auth_a_name>          Gives an additional UNIQUE NAME to your authorisation
    -s                                   Requests a session password for gVault
    -pp <1-64>                           Shows a PRINTABLE password between 1-64. e.g. -pp 10
    -ph <1-64>                           Shows a HEX password between 1-64. e.g.       -ph 24
    -pb <1-64>                           Shows a BASH escaped password between 1-64.   -pb 61
    -p6 <1-64>                           Shows a BASE64 encoded password from 1-64.    -p6 64
    -pw <write_this_file>                and DELETE the above secret file. -pp, -ph, -pb. (3s)

LOAD:
```


Loads a vault… an easy way to check you’re authenticated for it.

  **<code>gvault -v my_vault</code></strong>

  **<code>gvault -v /home/my_user/.my_vault.gvault</code></strong>


```
 gVault [my_vault] loaded successfully.
```





```
ENCRYPT:
    echo 'Please encrypt this message!!' | gencrypt my_vault >/dev/null
Encrypted [30] bytes in [1] chunk with an overhead of [38] bytes.
```


<span style="text-decoration:underline;">Simple echo:</span> 	  _(with some info on how it was encrypted)_:


```
    echo 'Please encrypt this message!!' | gencrypt my_vault | ginfo my_vault >/dev/null
Encrypted [30] bytes in [1] chunk with an overhead of [38] bytes.
[1]  gVault [my_vault] using MASTER [182] / 255 using [TWO] algorithm, [16] rounds
```


<span style="text-decoration:underline;">Simple echo:</span> 	_(with some info on how it was encrypted)_:


```
    echo 'Please encrypt this message!!' | gencrypt my_vault | ginfo my_vault >/dev/null
Encrypted [30] bytes in [1] chunk with an overhead of [38] bytes.
[1]  gVault [my_vault] using MASTER [220] / 255 using [AES] algorithm, [14] rounds 
```


<span style="text-decoration:underline;">File + some info:</span>


```
    cat /tmp/ip_save.dat | gencrypt my_vault | ginfo my_vault >/dev/null
[1]  gVault [my_vault] using MASTER [74] / 255 using [TWO] algorithm, [16] rounds
[2]  gVault [my_vault] uses dual-HKDF + a unique key [SER] algorithm, [32] rounds
[3]  gVault [my_vault] uses dual-HKDF + a unique key [RC6] algorithm, [20] rounds
[4]  gVault [my_vault] uses dual-HKDF + a unique key [AES] algorithm, [14] rounds
[5]  gVault [my_vault] uses dual-HKDF + a unique key [TWO] algorithm, [16] rounds
Encrypted [670750] bytes in [5] chunks with an overhead of [246] bytes.
```


<span style="text-decoration:underline;">Customer BUFFER size:</span> 	_(You can override the *STDIN buffer size which defaults at 10MB,  10 * 1024 * 1000)_:


```
    cat /tmp/very_large_file | gencrypt my_vault 102400000 >/dev/null 
```





```
TAR CREATE:	(plus gZip)
tar -czf - /tmp       | gencrypt test >./tar_of_tmp_dir.tzg
tar -czf - /var       | gencrypt test >./tar_of_var_dir.tzg
tar -czf - /usr/local | gencrypt test >./tar_of_usr_local_dir.tzg
tar -czf - /home /etc | gencrypt test >./tar_of_home_etc_dir.tzg

TAR VIEW:
  	cat ./tar_of_tmp_dir.tzg | gdecrypt test | tar -tvz

TAR EXTRACT:	(including unzip)
  	cat ./tar_of_tmp_dir.tzg | gdecrypt test | tar -xz

(The file ext. ".tzg" is used for a TAR + ZIP + gVault encrypted archive).
```





```
AUTHORISE:   (example 1)
```


Authorises a running process to utilise a g-Vault that you’re authenticated with. Useful to allow cron or other scripts requiring non-interactive authentication against a g-Vault.

Here, the script “<code><em>/usr/local/bin/my_backup.sh</em></code>“ and <strong>only </strong>this script which <strong>must </strong>be run from cron (or <strong>PID 956</strong> in this instance) shall authenticate against the g-Vault named <code><em>"my_vault"</em></code>.


```
gvault -v my_vault -e /usr/local/bin/my_backup.sh -p crond
 Authorising gVault [my_vault] for the running process PID [956] for the executable [/usr/local/bin/my_backup.sh ]

AUTHORISE:   (example 2)
```


Authorise <span style="text-decoration:underline;">anyone</span> on the server the ability to “ENCRYPT” only using the gVault “my_vault”. The “-n” parameter is utilised here and server-wide access is authorised as all processes are parents of PID [1].


```
gvault -v my_vault -e /usr/local/bin/gencrypt -n /full/path/.my_vault.gvault -p 1
```


It’s important to specify the full path to the g-Vault in the <span style="text-decoration:underline;">above example</span> as otherwise “**gencrypt**” would look locally for a local g-vault relative to the logged in user and not the vault that you’re authorising for. Authenticated users still need standard UNIX permissions in order to be able to read the g-Vault and its associated pepper config typically stored in ~/etc/.




```
SECURE mySQL or similar:
```


Secure mySQL ‘root’ in one second by pasting the below as ‘root’ on your mySQL server. This example uses a vault named “**system**” and secret [**1**]. Please edit the scripts to match your own requirement which will take around 30 secs in that case.


```
mkdir ~/.tmp 2>/dev/null
mkdir ~/etc  2>/dev/null
MYSQL=`gvault -v system -pp 1`
echo "ALTER USER root@localhost IDENTIFIED BY '$MYSQL'" | mysql
echo "W2NsaWVudF0KdXNlcj1yb290CnBhc3N3b3JkPSdfZ3ZhdWx0X3NlY3JldF94XycK" | base64 -d  >~/etc/mysql_root_login.gvt
echo "IyEvYmluL3NoCmNhdCB+L2V0Yy9teXNxbF9yb290X2xvZ2luLmd2dCB8IGd2YXVsdCAtdiBzeXN0ZW0gLXBwIDEgLXB3IH4vLnRtcC8ubXlzcWxfcm9vdC4kJC5jb25mCm15c3FsIC0tZGVmYXVsdHMtZXh0cmEtZmlsZT1+Ly50bXAvLm15c3FsX3Jvb3QuJCQuY29uZiAiJEAiCg==" | base64 -d >/usr/local/bin/mysqll
chmod 500 /usr/local/bin/mysqll
chmod 400 ~/etc/mysql_root_login.gvt
echo "show databases" | mysqll
```


<p style="text-align: right">
[<strong>g</strong>-<strong>V</strong>ault <strong>T</strong>emplate]</p>



```
cat ~/etc/mysql_root_login.gvt /
  [client]
  user=root
  password='_gvault_secret_x_'

cat /usr/local/bin/mysqll
  #!/bin/sh
  cat ~/etc/mysql_root_login.gvt | gvault -v system -pp 1 -pw ~/.tmp/.mysql_root.$$.conf
  mysql --defaults-extra-file=~/.tmp/.mysql_root.$$.conf "$@"
```


Now login to mySQL using:

	**<code>mysqll -u root</code></strong>


```
SECURE REDIS:
```


Secure your REDIS server in less than a minute, this example uses the gVault **‘system’ **with password no. [**2**].

First it edits your /etc/redis.conf file and replaces the requirepass line as below and then adds a new command ‘redis-clii’ which brings up an authorised Redis shell. Super simple, super quick and seamless for the user. You should also consider connecting to REDIS over SSL however this is beyond the scope of gVault.



1. **Execute the following commands, or change to suit your requirement:**


```
GV_REDIS_PASS=`gvault -v system -pp 2`
_gv_sed_search='# requirepass.*$'
_gv_sed_replace="requirepass '$GV_REDIS_PASS'"
sed -i "s/$_gv_sed_search/$_gv_sed_replace/" /etc/redis.conf

```



2. **Create ‘redis-clii” as below and chmod 555:**


```
vi /usr/local/bin/redis-clii
  #!/bin/sh
  REDISCLI_AUTH=`gvault -v system -pp 2`
  redis-cli

chmod 555 /usr/local/bin/redis-clii

```



3. **You are secured!**


```
redis-clii

SECURE A CONFIGURATION FILE:
```


Securing configuration files is paramount to security, firstly ensure all your services are secured with an unhackable g-Vault secret and next secure your configuration files where appropriate. There are two main reasons for this:



1. Many legacy installations have secure secrets stored in custom configuration files.
2. Configuration data relinquish secrets of your organisation, a mySQL config may contain full details of all your replication machines, addresses and other such information for instance which is gold dust to a bad actor. An Apache SSL certificate configuration file gives full public and private key data to your SSL cryptography.

If your configuration is secured, and your services are secured and any key data files such as backups are encrypted then if you are compromised at ‘root’ level then only your infrastructure is compromised, not your underlying business. So you might become part of a botnet but you won’t be making the evening news or explaining to your customers that you’ve lost their data to a bad actor.

Additionally, some systems deliberately inhibit user security in-order to offer commercial offerings with that security enabled, the ethics of this are beyond the scope of g-Vault however one must make money to offer the offerings in the first place.

For example, for a mySQL derivative one must always encrypt data at rest. Securing the mysql client is important however securing the data at rest is critical and has a minimal performance overhead compared with the overall security gained. However, the key file for data-at-rest encryption, is, I quote:

“MySQL provides these keyring plugin choices:



* `keyring_file`: Stores keyring data in a file local to the server host. Available in MySQL Community Edition.
* `keyring_encrypted_file`: Stores keyring data in an encrypted, password-protected file local to the server host. Available in MySQL Enterprise Edition distributions.

I’m not picking on “mySQL” here, this is just an example amongst many that I am familiar with. The only point here is this is something g-Vault was designed to fix, and fix with a securer implementation than the purchased edition delivers. 

or example, for a mySQL derivative one mu

, if all your services are secured with an unhackable password and this password is not accessible to a bad actor whom has taken full control of your system

Many legacy installations have secure secrets stored in custom configuration files which must be secured. 

 Redis for instance has its master password stored in /etc/redis.conf which if we assume the system is hacked then this becomes accessible and your information is vulnerable.

We will secure this configuration file and additionally we’ll grant authorisation access to another user on the system in a secure and seamless manner. You can apply this technique to your own systems.

**Create a new ‘configuration’ directory:**

**  `mkdir       /usr/local/etc`**


```
 chown root  /usr/local/etc
 chgrp wheel /usr/local/etc
 chmod 770   /usr/local/etc
```


We don’t want to open up _/etc/_ to additional users so we will create a separate directory with separate permissions. We assume the user to be authenticated is in the “wheel” group as they will be starting and stopping services at an system admin level. Adjust to your own requirements.

**Create an encrypted hex dump of the configuration file:**

**  `cat /etc/redis.conf | gencrypt system`**

As a standard “gencrypt” will automatically output hex for encrypted information when it’s direct to the terminal rather than binary so the above will produce a binary hex-dump of the encrypted information.

Copy the HEX into your standard buffer by SELECTing it and using CTRL-C to COPY or adapt as you require.


```
GV_REDIS_PASS=
```


For the purposes of this example then we’ll 

Here we present a way to utilise gVault 

Secure your REDIS server in less than a minute, this example uses the gVault **‘system’ **with password no. [**2**].

First it e


```
[mysqld]
early-plugin-load=keyring_file.so
keyring_file_data=/usr/local/mysql/mysql-keyring/keyring
```


<p style="text-align: right">
[<strong>g</strong>-<strong>V</strong>ault <strong>T</strong>emplate]</p>


**FAQ:**

**Q. Where does g-Vault look for the pepper config during a vault load?**



1. /full/path/to/g-vault/location/etc/
2. ~/etc/
3. /etc/

System-wide g-vault(s) may therefore be stored in a system-wide _(or restricted of course)_ accessible location with a /etc directory coming from that location.



**MANUAL INSTALLATION:**

Yer, I get it, you have a production system and you wish to manually install… or maybe the install script didn’t work? The supplied install script shouldn’t break anything but hey, it’s hard to think of absolutely everything and it’s good to be wary of new stuff too especially with an all-in-one installer as supplied… So with that in-mind, here’s how to install manually for both peace of mind and for other operating systems that the installer does not support. g-Vault is not compatible with Windows.

You need a minimum version of PERL >= 5.20.0


```
#!/usr/local/_gvault/bin/perl
```


**REDHAT / CENTOS / ROCKY / ALMA:**

   `yum   update`

   `yum   install   curl   make   gcc   perl   systemd-devel   ta`r

**DEBIAN / UBUNTU:**


```
apt-get update
apt-get install perl build-essential libnet-ssleay-perl libsystemd-dev curl libextutils-pkgconfig-perl tar
```


**OTHER:**

  Please adapt/adjust as your operating system requires.

**BUGS:**

If you specify external authorisation for another user with a vault name the same as a personal vault name they own then it can get confused as to what config to load in and it can fail. If you want to share your vault then it is recommended to give it a unique name which is anyway generally a good idea especially in this specific circumstance.

Rather than call your vault “system”, call it “system_mark” or “system_root”... if you do call it “system” – that’s fine… but don’t share it with someone else who also has their own vault called “system” else things will fail if each vault as a different configuration file and gVault is unsure which to load in – as it doesn’t try them both cos well I always make sure I have unique vaults.

You’ll probably never encounter this but if you do, then well, I warned you at least.

So, please find easy peasy manual installation instructions with that in-mind:



1. Woof
2. Woof
3. Miaow

You disable the services.
