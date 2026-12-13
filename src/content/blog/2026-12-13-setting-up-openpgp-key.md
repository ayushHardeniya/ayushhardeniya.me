---
title: "setting up my openpgp key across debian, ubuntu and windows"
date: 2026-12-13
description: "My experience configuring and using a single OpenPGP key across Debian, Ubuntu, and Windows for Git commit signing."
tags: ["Beginner Friendly", "Learning by Doing", "OSS"]
draft: false
---

i'd already been using [GPG](https://gnupg.org/) to sign my Git commits from Debian on [WSL](https://learn.microsoft.com/en-us/windows/wsl/). It worked, so I didn't think much about it. Then I started using Ubuntu on WSL as well, and occasionally Git from Windows itself. That's when I realised that having GPG set up in one place doesn't mean it's ready everywhere.

Each environment has its own GPG home directory and keyring. My key was in Debian, but Ubuntu and Windows couldn't just use it automatically. I wanted to keep using the same identity and be able to sign commits from whichever environment I was working in.

This is how I set it up. I'm writing down what I actually checked and the commands I used, rather than trying to turn it into a universal GPG guide. Some of the paths and setup choices below are specific to my machine.

## where i started

[Debian](https://www.debian.org/) WSL was my original setup. GPG was installed, I'd already generated the keypair, and Git was configured to sign commits.

The key has a primary [RSA 4096-bit](https://datatracker.ietf.org/doc/html/rfc8017) key with signing and certification capabilities, and an RSA 4096-bit encryption subkey. I hadn't created a separate signing subkey, so the primary key was being used for signing.

Before moving anything, I checked what was already configured.

```bash
gpg --version
gpg --list-keys --keyid-format LONG --with-fingerprint --with-subkey-fingerprint
gpg --list-secret-keys --keyid-format LONG --with-fingerprint --with-subkey-fingerprint
git config --global --list --show-origin
```

I also checked the Git settings individually:

```bash
git config --global user.name
git config --global user.email
git config --global user.signingkey
git config --global commit.gpgsign
git config --global gpg.program
```

my Git identity is Ayush Sharma, using [************@gmail.com](mailto:************@gmail.com) as the commit email. The key has another `UID` as well: [************@gmail.com](mailto:************@gmail.com). I use the first address for my Git commits.

<u>Output</u>:

![Masked GPG and Git Configuration Terminal.png](../../assets/blog/setting-up-openpgp-key/masked-gpg-and-git-configuration.webp)

## the setup i was aiming for

I didn't want to create a separate key for every environment. I wanted the same key available in all three places:

| Environment | What I needed to do |
| --- | --- |
| Debian WSL | Keep the existing setup |
| Ubuntu WSL | Import the same key and configure Git |
| Windows | Install GPG, import the same key and configure Git |

The key structure stayed the same throughout. The primary key has the [SC] capabilities and the existing subkey has [E]. I didn't make a new key or create machine-specific signing subkeys for this.

![OpenPGP key listing showing the primary key and encryption subkey structure](../../assets/blog/setting-up-openpgp-key/openpgp-key-structure.webp)

## moving the key to ubuntu

Since Debian already had the working key, I used it as the starting point.

I exported the secret key so I could import it into the other environments. This file contains private key material, so it needs to be handled differently from a public-key export. I created a directory with restricted permissions first:

```bash
umask 077
mkdir -p ~/openpgp-transfer
chmod 700 ~/openpgp-transfer

gpg --armor --export-secret-keys YOUR_PRIMARY_FINGERPRINT \
  > ~/openpgp-transfer/secret-key-transfer.asc

chmod 600 ~/openpgp-transfer/secret-key-transfer.asc
```

Then I checked the permissions:

```bash
ls -l ~/openpgp-transfer/
stat -c '%a %n' ~/openpgp-transfer/secret-key-transfer.asc
```

I transferred the file to [Ubuntu](https://ubuntu.com/) using a private route and imported it there:

```bash
gpg --import ~/path/to/secret-key-transfer.asc
```

After importing, I listed the secret keys again:

```bash
gpg --list-secret-keys --keyid-format LONG --with-fingerprint --with-subkey-fingerprint
```

I compared the full primary fingerprint and the subkey fingerprint with the output from Debian. They need to match exactly. Seeing the same name or email address isn't enough to confirm that it's the same key.

![Masked GPG Key Import Terminal.png](../../assets/blog/setting-up-openpgp-key/masked-gpg-key-import.webp)

## configuring git on ubuntu

With the key imported, I set up [Git](https://git-scm.com/) with the same name, email and signing key I use on Debian.

```bash
git config --global user.name "Ayush Sharma"
git config --global user.email "************@gmail.com"
git config --global user.signingkey YOUR_PRIMARY_FINGERPRINT
git config --global commit.gpgsign true
git config --global gpg.program gpg
```

I checked the values afterwards:

```bash
git config --global --get user.name
git config --global --get user.email
git config --global --get user.signingkey
git config --global --get commit.gpgsign
git config --global --get gpg.program
```

My first signing attempt didn't work. GPG returned this:

```
Inappropriate ioctl for device
```

It turned out to be a [pinentry](https://gnupg.org/related_software/pinentry/index.html)/terminal issue, not a problem with the key. One thing to check in a WSL terminal is whether GPG knows which terminal to use:

```bash
export GPG_TTY="$(tty)"
gpgconf --kill gpg-agent
```

That was part of the troubleshooting. Depending on the terminal and pinentry setup, you might need to check the agent configuration too. I also looked into loopback pinentry while debugging, but I wouldn't copy those settings without understanding which pinentry mode the environment needs.

once I got past that issue, I could sign and verify using the imported key.

![GPG Signature Verification Terminal.png](../../assets/blog/setting-up-openpgp-key/gpg-signature-verification.webp)

## setting it up on windows

After Ubuntu, I moved on to [Windows](https://learn.microsoft.com/en-us/windows/). I installed [Gpg4win](https://www.gpg4win.org/) and opened a fresh [PowerShell](https://learn.microsoft.com/en-us/powershell/) window to check that GPG was available.

```powershell
gpg --version
gpgconf --list-dirs homedir
```

![PowerShell GnuPG Configuration Check.png](../../assets/blog/setting-up-openpgp-key/powershell-gnupg-configuration-check.webp)

I wanted to keep the GPG home directory in a location I had chosen instead of relying on the default. I kept the Windows setup under W:\GPG\ and used W:\GPG\home as the home directory.

I created the directory and set the user-level GNUPGHOME variable:

```powershell
New-Item -ItemType Directory -Force -Path "W:\GPG\home"
[Environment]::SetEnvironmentVariable("GNUPGHOME", "W:\GPG\home", "User")
```

after opening a new PowerShell window, I checked that the variable was set and that GPG was using the expected directory:

```powershell
$env:GNUPGHOME
gpgconf --list-dirs homedir
```

then I imported the same secret-key export:

```powershell
gpg --import "W:\path\to\secret-key-transfer.asc"
```

And checked the key listing:

```powershell
gpg --list-secret-keys --keyid-format LONG --with-fingerprint --with-subkey-fingerprint
```

just as I did on Ubuntu, I compared the full fingerprints with the original Debian output. That confirmed I had imported the same key, rather than another key with the same user ID.

![Redacted PowerShell Git and GPG Configuration.png](../../assets/blog/setting-up-openpgp-key/redacted-powershell-git-and-gpg-configuration.webp)

## git config on windows

I used the same Git settings on Windows:

```powershell
git config --global user.name "Ayush Sharma"
git config --global user.email "************@gmail.com"
git config --global user.signingkey YOUR_PRIMARY_FINGERPRINT
git config --global commit.gpgsign true
git config --global gpg.program gpg
```

to see the global configuration and where it came from:

```powershell
git config --global --list --show-origin
```

At this point, GPG was installed in all three environments, the same key was imported, and Git was configured to sign commits.

## testing the signatures

I didn't want to assume everything was working just because the key appeared in the key listing. I wanted to actually sign something and verify it.

For a quick clear-sign test:

```bash
printf '%s\n' 'OpenPGP signing test' | gpg --clearsign
```

I also tried a detached signature with a small text file:

```bash
printf '%s\n' 'OpenPGP signing test' > /tmp/openpgp-test.txt
gpg --armor --detach-sign /tmp/openpgp-test.txt
gpg --verify /tmp/openpgp-test.txt.asc /tmp/openpgp-test.txt
```

![Terminal output from GPG clear-sign and detached signature verification tests](../../assets/blog/setting-up-openpgp-key/openpgp-signature-test-output.webp)

And I tested [Git signing](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work) in a temporary repository:

```bash
mkdir openpgp-git-test
cd openpgp-git-test
git init
printf 'test\n' > README.md
git add README.md
git commit -m "Test OpenPGP commit signing"
git log -1 --show-signature
```

![OpenPGP Git Commit Verification Terminal.png](../../assets/blog/setting-up-openpgp-key/openpgp-git-commit-verification.webp)

When checking the output, I looked for the good-signature result and checked the signing identity/fingerprint. GPG can also show a local trust warning such as [unknown]. That relates to the local trust database; it doesn't automatically mean the signature itself is invalid. I still compare the fingerprint with the one I expect.

I repeated the signing checks in the different environments instead of treating the Debian test as proof that everything else was working too.

## adding the public key to the platforms i use

Getting local signing to work was one part of it. I also wanted the platforms where I host code to recognise the same key.

I exported the public key with:

```bash
gpg --armor --export PRIMARY_FINGERPRINT
```

this gives the ASCII-armored public-key block. That's the one to add to a platform's GPG-key settings. The secret-key export should never be uploaded.

I already had the key on [Debian Salsa](https://salsa.debian.org/ayushhardeniya). I checked it on [GitHub](https://github.com/ayushHardeniya), [GitLab](https://gitlab.com/ayushhardeniya) and [Codeberg](https://codeberg.org/ayushhardeniya) too, so the same public key is available across the platforms I use.

**Salsa**:

![GitHub GPG Keys Settings Panel.png](../../assets/blog/setting-up-openpgp-key/github-gpg-keys-settings.webp)

Some platforms ask you to prove that you control the private key. The usual flow is that the platform gives you a temporary token, you sign it locally, and then submit the signature.

For example, if the token is in a shell variable:

```bash
printf '%s' "$TOKEN" | \
  gpg --armor --default-key PRIMARY_KEY_ID --detach-sign
```

The token comes from the platform and may change, so I used the one it provided at the time. I wouldn't put tokens or verification signatures in screenshots.

## backups and the revocation certificate

Once the key was working in multiple places, I didn't want to rely only on those installations. I created a separate backup directory in Debian:

```bash
mkdir -p ~/openpgp-backup
chmod 700 ~/openpgp-backup
```

Then I exported the secret key into it:

```bash
umask 077
gpg --armor --export-secret-keys PRIMARY_FINGERPRINT \
  > ~/openpgp-backup/secret-key-backup.asc
chmod 600 ~/openpgp-backup/secret-key-backup.asc
```

I checked the permissions:

```bash
ls -l ~/openpgp-backup/
stat -c '%a %n' ~/openpgp-backup
stat -c '%a %n' ~/openpgp-backup/*
```

The directory should be private (700) and the file should be readable only by its owner (600). This is still a secret-key export. It needs to be stored safely, ideally as an encrypted offline backup, and tested before relying on it or removing other copies.

I also looked into generating a revocation certificate. It's something worth preparing ahead of time. If the key is compromised or you no longer want it to be trusted, the certificate can be used to revoke it.

The command is:

```bash
gpg --output ~/openpgp-backup/revocation-certificate.asc \
  --gen-revoke PRIMARY_FINGERPRINT
```

when GPG asks for a reason, `0 — No reason specified` is fine for a certificate prepared in advance. Just generating the certificate doesn't revoke the key; the revocation has to be imported/published to take effect. The certificate itself should be kept somewhere safe.

![GPG Revocation Backup in Terminal.png](../../assets/blog/setting-up-openpgp-key/gpg-revocation-certificate-backup.webp)

The `-rw-------` permissions demonstrate that the files are accessible only to their owner.

## where i ended up

This is what the setup looks like now:

| Environment | GPG installed | Same key imported | Git signing configured |
| --- | --- | --- | --- |
| Debian WSL | Yes | Original setup | Yes |
| Ubuntu WSL | Yes | Yes | Yes |
| Windows | Yes | Yes | Yes |

I also checked the public key on [Debian Salsa](https://salsa.debian.org/ayushhardeniya), [GitHub](https://github.com/ayushHardeniya), [GitLab](https://gitlab.com/ayushhardeniya) and [Codeberg](https://codeberg.org/ayushhardeniya).

Specifically, I learned from doing this is that installing GPG is probably the straightforward part. The parts I had to pay more attention to were moving the key safely, comparing fingerprints after importing it, making sure Git was using the right key, and testing an actual signature in each environment.

I kept the same primary key and encryption subkey throughout. I haven't moved to separate signing subkeys for different machines. Maybe I'll revisit that later, but for now I wanted one consistent setup that I could use from Debian, Ubuntu and Windows.

And just to be clear: the public key is meant to be shared. The secret key, passphrase, revocation certificate contents and temporary verification tokens are not.

---

*~ ayushHardeniya*
