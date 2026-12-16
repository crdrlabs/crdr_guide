# Post-2026 SSH Key Upgrade Guide

It's recommended that you read the whole guide before taking any action.

------------------------------------------------------------------------

## Basic idea

* There may or may not have been disclosure of Elliptic Curve attacks
  * The NSA press release is vague, but we must assume it is serious
  * Especially 256-bit elliptic curve
  * E.g. everybody's favorite ED25519
  * The Post Quantum Crypto (PQC) algs should be used but are new
  * Trust neither (post quantum nor classical), but instead require both
    * So-called hybrid keys

### Specific key algorithms to migrate away from

* P-256 ECDH (for key exchange)
* P-256 ECDSA (for signing)
* ED25519 (for key exchange)
* Curve25519 (for signing)

### TLDR simple plan

* Three things need adjustment--key exchange, host keys, and user keys
* Ensure hybrid key exchange is enabled and correctly negotiated
* Generate P-384 and RSA-4096 host keys
* Begin migrating user authentication keys
  * P-384 now
  * Hybrid when available (mldsa44-ed25519 if OpenSSH 10.6p2+ on both sides)

------------------------------------------------------------------------

## Key exchange algorithms

* This is said to be the highest priority to address
  * "store now, decrypt later" risk
* OpenSSH has offered post-quantum key exchange since v9.0 (April 2022)
* OpenSSH defaults to post-quantum key exchange since v10.0 (April 2025)
  * The algorithm to look for is `mlkem768x25519-sha256`
  * Starting in v10.1 it will warn if you unsafe kex is attempted
* You're probably good in this regard if all your hosts are modern
  * (meaning, both source and destination are modern and up-to-date)

### Querying available key exchange algorithms

This will tell you what's available, but not necessarily the preferred order:

```
ssh -Q kex
```

### Looking at system prefered order of key exchange algorithms

The order of preference will be dictated by client preference, but
constrained by the list acceptable to the server.

This might be in `/etc/ssh_config` but might also be in a location like
`/etc/crypto-policies/back-ends/openssh.config` (if you choose to hack that
file, you would need to run `update-crypto-policies`).

On any modern system, you should see all the `mlkem*` entries first.

If they're not available, you can try limiting to stronger prior algorithms,
such as `sntrup761x25519-sha512@openssh.com` and `ecdh-sha2-nistp384`.  The
sntrup one is available in older versions of SSH (such as OpenSSH 8.6 on a Mac
Pro that is not getting updates).  Such older versions don't know about
`mlkem768x25519-sha256` et al.  By making both sides include the
`sntrup761x25519-sha512@openssh.com` entry, we provide a safe option.  The
`ecdh-sha2-nistp384` entry provides yet another safe option for even older SSH
versions, just in case.

### Checking what actually gets used with a particular remote host

```
ssh -v whateverhost exit 2>/tmp/sshdbg.txt
grep 'kex: algorithm:' /tmp/sshdbg.txt
```

It SHOULD say something like `mlkem768x25519-sha256`.

It SHOULD *NOT* say `curve25519-sha256` or similar.

### Forcing the issue by hacking the server config

You might not want to do this if you think your vendor will soon address the
issue, but if it's an old host that you have to take charge of, you can put
this line in `/etc/ssh/sshd_config` to constrain the key exchange algorithms.
As in the host key section, always check with `sshd -T` before restarting.

```
KexAlgorithms sntrup761x25519-sha512@openssh.com,ecdh-sha2-nistp384,ecdh-sha2-nistp521
```

If you have `mlkem768x25519-sha256` then that should be the preferred option,
but it probably already would be.  The above is in case you have old OpenSSH.

------------------------------------------------------------------------

## User keys

You can list the types of user public key authentication algorithms your SSH
version supports via the following command:

```
ssh -Q PubkeyAcceptedKeyTypes
```

Bear in mind, to use a given algorithm, both sides have to support it.

Ideal is `mldsa44-ed25519` but old versions might not support it.
Use `ssh -V` to check for OpenSSH version 10.6p2 or later.

Regardless, don't just jettison the old keys until you verify the new ones
work across all the combinations you need.  You can use your `.ssh/config`
file to prefer the modern keys for modern connection destinations, but use
a less modern alternative when necessary (you still should generate a safe
key in that case such as RSA-4096, P-384, or P-521).

### Key generation (mldsa44-ed25519)

NOTE: this will seem to work fine with OpenSSH 10.6p1, but the client and
server will refuse to accept `ssh-mldsa44-ed25519` as a valid option in the
`PubkeyAcceptedAlgorithms` negotiation preferences configuration.  Remember
that when you modify sshd config, you can test that you have a valid config
with `sshd -T` before bringing everything crashing down.

In order for this to work, both server and client need to be on 10.6p2+,
so this is presented here for posterity but *AT TIME OF WRITING WILL NOT WORK*
on any commonly available systems other than rolling style (bleeding edge)
distros like Fedora Rawhide, Debian Testing, Arch Rolling, Gentoo, etc.

But if you have the luxury of working with those, here's how to create a
good modern hybrid quantum-resistant key:

```
ssh-keygen -t mldsa44-ed25519
```

### Key generation (RSA-4096)

If you can't use mldsa44-ed25519 at the moment, the next best option is
a stronger classical key.  RSA-4096 keys are large and slow, unfortunately,
and could still be vulnerable if/when quantum attacks are developed.

```
ssh-keygen -t rsa -b 4096
```

### Key generation (P-384 and P-521)

The NSA recommends ECDSA 384 keys, or  or ECDSA 521 for high security.  Yes,
521 bits, no, not 512 bits.  Long story.

The NSA advisory seemed to warn against P-256, and ED25519, but mentioned P-384
as a sortof base minimum if using ECDSA.

P-384 is more common and standardized (and of course faster), while P-521 is
more secure.

Minor trivia, there has historically been suspicion of NSA's involvement in the
ECDSA parameter choices, but AFAIK no specific accusations have ever been
made or proven in terms of them pushing a cipher for which they have special
knowledge re exploitation.  If they did have that knowledge, one can imagine
that likely it would have leaked, and the adversaries would also have it, and
they would no longer recommend it.  Also, Anthropic says the seeds for P-192,
P-224, P-256, P-384, and P-521, are consistent with lrand48 initialized with
unix timestamps.

#### ECDSA 384 bit (aka P-384)

```
ssh-keygen -t ecdsa -b 384
```

#### ECDSA 521 bit (aka P-521)

```
ssh-keygen -t ecdsa -b 521
```

### Updating

Add the .pub contents to `authorized_keys` as usual, adjust .config to prefer
the new key for the destinations of interest, test with ssh -v, make sure it
all works before removing the old key from `authorized_keys` at the destination.

### Hacking the system config

Hopefully the system config will automatically be updated by the OS vendor
to prefer the hybrid keys, but if necessary, you can update `sshd_config`
to insist on safer authentication with stronger keys, essentially disallowing
weak keys, bearing in mind that this would disrupt people who are currently
using weak keys:

```
PubkeyAcceptedAlgorithms ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,rsa-sha2-512
```

(or if you have the new hybrid keys...)

```
PubkeyAcceptedAlgorithms mldsa44-ed25519,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,rsa-sha2-512
```

As with the host keys section below, remember to test before restarting sshd.

### Verifying

Connect via `ssh -v` and look for the 'Server accepts key:' line.

------------------------------------------------------------------------

## Host keys

You can list the types of host key algorithms your SSH version supports via
the following command:

```
ssh -Q HostKeyAlgorithms
```
Bear in mind, to use a given algorithm, both sides have to support it.

Unfortunately, the HostKeyAlgorithms preference sequence built into the system
config typically puts plain EC25519 first.  At some point, vendors will
probably automatically adjust the HostKeyAlgorithms field.  Otherwise, you
would need to hack that on the src and dest systems, which may lead to
headaches if/when the vendor wants to push the preferred solution later.
Hopefully they'll figure out a smooth path that just works for everybody.

### Key regeneration (more secure)

#### Classical

For now, you may wish to regenerate more hardened classical crypto keys, which
the OS vendor upgrades will probably not do for you:

```
ssh-keygen -t ecdsa -b 384 -f /etc/ssh/ssh_host_ecdsa_key
ssh-keygen -t rsa -b 4096 -f /etc/ssh/ssh_host_rsa_key
```

BUT NOTE: that can cause ssh `known_hosts` failures for hosts that memorized
the old keys.  Be aware of the potential disruption.

#### Hybrid

For OpenSSH v10.6p2+, if you run ```ssh-keygen -A``` it will generate all
host keys, including the new hybrid mldsa44-ed25519 keys.  Running that
command presumably won't update P-256 to P-384 or RSA-3072 to RSA-4096,
so you'd probably want to do those manually as above.

### Secure HostKeyAlgorithms options

Ideally the vendor will do this for you, but you can do it yourself.

If you are on an old version of OpenSSH that you think might not be upgraded
in a timely way or perhaps ever, you should go ahead and manually hack
the config (e.g. `/etc/ssh/sshd_config`) to only use secure keys:

```
HostKeyAlgorithms ecdsa-sha2-nistp384,rsa-sha2-512
```

Or, if you have the newer hybrid keys, you should include and prefer those:
```
HostKeyAlgorithms mldsa44-ed25519,ecdsa-sha2-nistp384,rsa-sha2-512
```

If you prefer to be less prescriptive, you can instead try blocking all the
vulnerable algorithms like so:

```
HostKeyAlgorithms -ssh-dss,ssh-ed25519*,sk-ssh-ed25519*,ecdsa-sha2-nistp256*,sk-ecdsa-sha2-nistp256*
```

### Safety first

**Always remember to run the following command to test config validity
before restarting sshd!**

```
sshd -T
```

If it reports an error, fix that before restarting sshd.

### Restarting

On most linux systems:

```
systemctl restart sshd
```

or, on mac:

```
launchctl kickstart -k system/com.openssh.sshd
```

### Verifying

Connect via `ssh -v` and look for the 'kex: host key algorithm:' line.

------------------------------------------------------------------------

## Further information

* [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/)
* [OpenSSH notes on Post-Quantum Cryptography](https://www.openssh.org/pq.html)
* [Mastodon post from IPng networks](https://ublog.tech/@IPngNetworks/117734394521983590)
