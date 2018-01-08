# Before 10.5
Before Leopard, OS X had no special support for SSH private keys. The `ssh-agent` and `ssh-add` utilities worked just like on other systems.

# 10.5 - 10.11
With Leopard Apple introduced Keychain integration for SSH private keys.
This worked by patching the `ssh-agent` binary: When a passphrase was requested, the agent would try to look up the file's passphrase in the user's "Login" keychain. If none was found it would present a little GUI dialog asking for the passphrase:
```
+-------------------------------------------------+
|  Enter your password for the SSH key "id_rsa".  |
|                                                 |
|  Password: [__________________________________] |
|            [ ] Show password                    |
|            [ ] Remember password in my keychain |
| [>] Details                                     |
|                                 [Cancel] [ OK ] |
+-------------------------------------------------+
```

The lookup looks like this:
```c
SecKeychainFindGenericPassword(
	NULL,                        // keychain = default
	3,                           // service name length
	"SSH",                       // service name
	filename_len,                // account name length
	(const char *)utf8_filename, // account name
	NULL,                        // out password length
	NULL,                        // out password data
	&itemRef                     // out SecKeychainItemRef
);
```

> **Note 1:** The ssh agent would accept user preferences for domain `org.openbsd.openssh`:
> 
> | Pref Key             | Type | Description                                                                          |
> |----------------------|------|--------------------------------------------------------------------------------------|
> | `KeychainIntegration`| BOOL | If set to `NO` would disable storing, reading, iterating and removing passphrases from Keychain |
> | `AskPassGUI`         | BOOL | If set to `NO` getting a passphrase from Keychain or user input would fail (but on start of the agent all passphrases present in Keychain would still be loaded!)            |

For source code see (e.g. 10.11.6):
* [keychain.c](https://opensource.apple.com/source/OpenSSH/OpenSSH-195.40.1/openssh/keychain.c.auto.html)
* [ssh-agent.c](https://opensource.apple.com/source/OpenSSH/OpenSSH-195.40.1/openssh/ssh-agent.c.auto.html)

> **Note 2:** Keychain requires a list of applications which may access a keychain item. This was by default set to:
> * `/usr/bin/ssh`
> * `/usr/bin/ssh-agent`
> * `/usr/bin/ssh-add`

# 10.12+
With Sierra Apple changed the implementation completely, probably in order to promote cloud keychains and/or sandboxing. The two critical changes are:

**First,** the `ssh-agent` binary no longer does keychain lookups. Instead this logic was moved to `ssh-add` and `ssh`. This means `ssh-add -A` has to be called now, to load all passphrases and private keys from keychain. Additionally the GUI dialog has been removed and macOS will fall back to a CLI prompt again, if no passphrase is found in keychain. 

However, this time Apple opted to automatically store any valid passphrase in keychain if 
* `ssh-add` was called with `-A` or `-K` arguments, **OR** 
* `ssh` was called without disabling keychain integration (see below).

**Second,** the "Login" keychain is no longer used, neither for lookup nor for storage. Apple now uses the "Local Items" keychain, which is a `sqlite3` database stored in `~/Library/Keychains/<machine uuid>/keychain-2.db`. This keychain format is completely different from the "old" keychains and is used with Apple's .mac/MobileMe/iCloud "Cloud Keychain", i.e. cross-device synchronization.
The lookup now looks like this:
```objc
NSDictionary	*searchQuery = @{
	(id)kSecClass:           (id)kSecClassGenericPassword,
	(id)kSecAttrAccount:     filename,
	(id)kSecAttrLabel:       [NSString stringWithFormat: @"SSH: %@", filename],
	(id)kSecAttrService:     @"OpenSSH",
	(id)kSecAttrNoLegacy:    @YES,
	(id)kSecAttrAccessGroup: @"com.apple.ssh.passphrases",
	(id)kSecReturnData:      @YES
};

ret = SecItemCopyMatching((CFDictionaryRef)searchQuery, (CFTypeRef *)&passphraseData);
```

> **Note 1:** As mentioned in multiple places, the previous default behavior (store passphrase only for current session) can be restored on 10.12+ by adding this configuration to the `~/.ssh/config` file:
> ```
> Host *
>   UseKeychain no
>   AddKeysToAgent yes
> ```

Apple actually mentions the strange behavior of storing every passphrase in Keychain without confirmation in the `ssh_config` manpage:

```
    UseKeychain
        On macOS, specifies whether the system should search for passphrases 
        in the user's keychain when attempting to use a particular key. When 
        the passphrase is provided by the user, this option also specifies whether 
        the passphrase should be stored into the keychain once it has been 
        verified to be correct.  
        The argument must be ``yes'' or ``no''.
        The default is ``no''.
```

> **Note 2:** With sandboxing, all applications that wish to access the keychain item must have an entitlement for the keychain access group (in this case: `com.apple.ssh.passphrases`)