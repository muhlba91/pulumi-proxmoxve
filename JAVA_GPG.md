# Maven Central Signing Key: Generate and Extend

Always work in a throwaway `GNUPGHOME` so nothing touches the real keyring, and capture the exported secret key and fingerprint before deleting the temp dir; those are the only artifacts needed to renew the key later.

## Generate a New Key

Generate a 10-year primary signing key and encryption subkey, publish the public key to the keyserver and export the secret key material:

```bash
# create a throwaway keyring
GNUPGHOME=$(mktemp -d)
export GNUPGHOME

# generate a primary signing key with 10 years validity (prompts for a passphrase unless --batch --pinentry-mode loopback --passphrase '...' is added)
gpg --quick-generate-key "Daniel Muehlbachler-Pietrzykowski <dev@muehlbachler.io>" ed25519 sign 10y

# read the primary key fingerprint
FPR=$(gpg -k --with-colons "dev@muehlbachler.io" | awk -F: '/^fpr:/{print $10; exit}')

# add an encryption subkey
gpg --quick-add-key "$FPR" cv25519 encr 10y

# publish the public key so Maven Central can verify signatures
gpg --keyserver keyserver.ubuntu.com --send-keys "$FPR"

# export the secret key material for safekeeping and later re-import
gpg --armor --export-secret-keys "$FPR" > "$GNUPGHOME/signing_key.asc"   # -> java/signing_key
echo "$FPR"                                                             # -> java/signing_key_id
# passphrase entered above                                              # -> java/signing_password
```

Verify the key is retrievable from the keyserver before deleting the temp dir:

```bash
gpg --keyserver keyserver.ubuntu.com --recv-keys "$FPR"   # succeeds with uid intact
```

Store `"$GNUPGHOME/signing_key.asc"`, `$FPR` and the passphrase in Vault under mount `github-pulumi-proxmoxve` at `java/signing_key`, `java/signing_key_id` and `java/signing_password` (see `fnox.toml`).

Delete the temp dir:

```bash
rm -rf "$GNUPGHOME"
```

## Extend an Existing Key

**Attention**: Export `SIGNING_KEY` and `SIGNING_PASSWORD` (or run through `fnox exec --`) before running these commands.

Re-import the stored secret key into a throwaway keyring, extend expiry by 10 years, republish the public key and re-export the updated secret key:

```bash
# create a throwaway keyring
GNUPGHOME=$(mktemp -d)
export GNUPGHOME

# write and import the stored secret key
printf '%s\n' "$SIGNING_KEY" > "$GNUPGHOME/key.asc"
gpg --batch --pinentry-mode loopback --passphrase "$SIGNING_PASSWORD" \
  --import "$GNUPGHOME/key.asc"

# read the primary key fingerprint
FPR=$(gpg -k --with-colons | awk -F: '/^fpr:/{print $10; exit}')

# extend the primary key and all subkeys by 10 years
gpg --quick-set-expire "$FPR" 10y "*"

# republish: expiration changes must be redistributed to the keyserver
gpg --keyserver keyserver.ubuntu.com --send-keys "$FPR"

# re-export: secret key material is unchanged, but the updated self-signature must be exported
gpg --armor --export-secret-keys "$FPR" > "$GNUPGHOME/signing_key.asc"   # -> updated java/signing_key
```

Confirm the new expiry timestamps before deleting the temp dir:

```bash
gpg -k --with-colons "$FPR" | awk -F: '/^pub|^sub/{print $1, $7}'   # unix expiry timestamps
```

Update `java/signing_key` in Vault under mount `github-pulumi-proxmoxve` (`fnox.toml`) with the contents of `"$GNUPGHOME/signing_key.asc"`.

Delete the temp dir:

```bash
rm -rf "$GNUPGHOME"
```

## Validate an Exported Key

**Attention**: Export `SIGNING_KEY`, `SIGNING_KEY_ID` and `SIGNING_PASSWORD` (or run through `fnox exec --`) before running these commands.

Run this check after generating or extending a key: it verifies the export is complete, unexpired, published and able to sign. Use a fresh temp dir so validation matches a clean import.

```bash
# create a throwaway keyring and write the exported key
GNUPGHOME=$(mktemp -d)
export GNUPGHOME
printf '%s\n' "$SIGNING_KEY" > "$GNUPGHOME/key.asc"

# 1) check structure: output must include both ":secret key packet:" and ":secret sub key packet:"; a lone subkey packet means the export omitted the primary key (e.g. --export-secret-subkeys instead of --export-secret-keys)
gpg --dearmor < "$GNUPGHOME/key.asc" > "$GNUPGHOME/key.gpg"
gpg --list-packets "$GNUPGHOME/key.gpg" | grep -E "packet:|expires"

# 2) import the key and confirm future expiry dates on sec and ssb
gpg --batch --import "$GNUPGHOME/key.asc"
gpg --list-secret-keys --keyid-format=long --with-fingerprint

# 3) sign a test file and verify the detached signature
echo "validation" > "$GNUPGHOME/test.txt"
gpg --batch --pinentry-mode loopback --passphrase "$SIGNING_PASSWORD" \
  --local-user "$SIGNING_KEY_ID" --detach-sign "$GNUPGHOME/test.txt"
gpg --verify "$GNUPGHOME/test.txt.sig" "$GNUPGHOME/test.txt"   # -> "Good signature from ..."

# 4) fetch the public key from the keyserver (what Maven Central checks)
gpg --keyserver keyserver.ubuntu.com --recv-keys "$SIGNING_KEY_ID"

# clean up the throwaway keyring
rm -rf "$GNUPGHOME"
```

All four checks must pass before relying on the key for a release.
