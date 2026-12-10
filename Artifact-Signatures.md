This page describes how Wren Security release artifacts are signed, how to verify them, and how the signing key is managed.

## Release signing key

All Wren Security release artifacts published from 2027-01-01 onwards are signed with the following OpenPGP key:

```
pub   nistp384 2026-12-09 [C] [expires: 2031-12-08]
      B0DB D7CF C174 91BE 31EE  95BF 9CBA F0F7 AB41 E1E1
uid   Wren Security (Release Signing Key) <releases@wrensecurity.org>
sub   nistp384 2026-12-09 [S] [expires: 2028-12-08]
      E76C 9F32 B02D CEFC B559  875E B48E 7537 5C54 9A6F
sub   nistp384 2026-12-09 [S] [expires: 2028-12-08]
      08FB F7A1 F20A 860C 2273  B3F7 3011 8BC1 F539 BDB7
```

The public key is available from:
- [KEYS](https://wrensecurity.org/KEYS) file on the website (see also the [Signing Keys](https://wrensecurity.org/community/signing-keys.html) page)
- [keys.openpgp.org](https://keys.openpgp.org/search?q=B0DBD7CFC17491BE31EE95BF9CBAF0F7AB41E1E1)
- [keyserver.ubuntu.com](https://keyserver.ubuntu.com/pks/lookup?search=0xB0DBD7CFC17491BE31EE95BF9CBAF0F7AB41E1E1&op=index)

### Signing subkeys

Each signing subkey belongs to one release manager:

| Subkey fingerprint | Release manager | Status |
|---|---|---|
| `E76C 9F32 B02D CEFC B559  875E B48E 7537 5C54 9A6F` | [@pavelhoral](https://github.com/pavelhoral) | active |
| `08FB F7A1 F20A 860C 2273  B3F7 3011 8BC1 F539 BDB7` | [@karelmaxa](https://github.com/karelmaxa) | active |

When a subkey is revoked, it stays in the table so that signatures on earlier releases can still be attributed.

### Key structure

- The **primary key** is used only to certify subkeys and is never used for day-to-day signing.
  It is stored securely, separately from the release managers' machines.
- Each **release manager** has their own **signing subkey**.
  The subkey is generated directly on the release manager's hardware token (YubiKey) and cannot be exported from it.
- Every signature records the fingerprint of the subkey that made it, so it is always known who signed a release.

Consumers trust the **primary key fingerprint** only.
Subkeys can be added, rotated or revoked without any change on the consumer side.

The key uses the NIST P-384 curve and the OpenPGP v4 key format, which is supported by common verification tools (GnuPG, `pgpverify-maven-plugin`, Gradle dependency verification).

## Previous signing key

Releases published before 2027-01-01 are signed with the previous key:

```
pub   rsa2048 2017-07-02 [SC]
      55D6 ADA2 8F57 96F7 3ED4  F841 0E17 DF45 C081 F89B
uid   Wren Security (Official signing key of the Wren Security project) <info@wrensecurity.org>
```

The previous key has **not been compromised**.
It was replaced because of its age and its legacy RSA 2048-bit cryptography.
It is no longer used for new releases, but it remains valid for verifying releases published before the transition.

The old and the new key have cross-signed each other, and the transition is announced in a [statement signed by both keys](https://wrensecurity.org/key-transition.txt).
If you trust the old key, you can check the certification of the new key:

```bash
gpg --check-sigs B0DBD7CFC17491BE31EE95BF9CBAF0F7AB41E1E1
```

## Verifying artifacts

Each published artifact has a detached signature in a file with the `.asc` suffix.

To verify an artifact manually:

```bash
gpg --recv-keys B0DBD7CFC17491BE31EE95BF9CBAF0F7AB41E1E1
gpg --verify wrensec-parent-<version>.pom.asc wrensec-parent-<version>.pom
```

The output shows the fingerprint of the signing subkey together with the primary key fingerprint.
Check that the primary key fingerprint matches the one above.

When verifying dependencies with Maven (e.g. `pgpverify-maven-plugin`), Gradle or similar tools, trust the primary key fingerprint.
During the transition period, trust both the new and the previous key:

```
org.wrensecurity.* = 0xB0DBD7CFC17491BE31EE95BF9CBAF0F7AB41E1E1, 0x55D6ADA28F5796F73ED4F8410E17DF45C081F89B
```

Wren Security projects share the list of trusted keys in [wrensec-pgp-whitelist](https://github.com/WrenSecurity/wrensec-pgp-whitelist).

## Signing releases

Artifacts are signed by `maven-gpg-plugin` in the `sign` profile defined in [wrensec-parent](https://github.com/WrenSecurity/wrensec-parent).
The plugin signs the artifact, the POM and all attached artifacts.

Each Wren Security project contains a `.mvn/maven.config` file that sets the `wrensec.project` property:

```
-Dwrensec.project=true
```

A release manager signs with their own subkey on their YubiKey.
To make sure GnuPG uses the right subkey, set `gpg.keyname` to the subkey fingerprint with a `!` suffix in a profile in `~/.m2/settings.xml`.
The profile is activated by the `wrensec.project` property, so the subkey is used only when building Wren Security projects:

```xml
<profile>
  <id>wrensec</id>
  <activation>
    <property>
      <name>wrensec.project</name>
    </property>
  </activation>
  <properties>
    <gpg.keyname>MY_SUBKEY_FINGERPRINT!</gpg.keyname>
  </properties>
</profile>
```

Without the `!` suffix, GnuPG may choose a different signing subkey of the same primary key.
GnuPG asks for the YubiKey PIN through pinentry, and the YubiKey requires a touch to confirm signing.

To check the setup before a release:

```bash
gpg --card-status
echo test | gpg -u MY_SUBKEY_FINGERPRINT! --clearsign | gpg --verify
```

## Key management

- Signing subkeys expire after 2 years and are extended or rotated before they expire.
- When a release manager joins or leaves, or a YubiKey is lost, the primary key is used to add or revoke the subkey, and the updated public key is published.
  Tools that cache keys may need to refresh them.
- The primary key expires after 5 years and its expiry is extended before then.

Report a suspected compromise of a signing key to disclosure@wrensecurity.org, following the [disclosure policy](https://wrensecurity.org/community/disclosure.html).
