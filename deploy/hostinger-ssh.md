# Hostinger SSH access — The Stylish Stoner Boutique

Connection details for the production server hosting thestylishstonerboutique.com.

## Connection details

| Field | Value |
|---|---|
| Host | `46.202.197.97` |
| Port | `65002` |
| User | `u773899306` |
| Auth  | SSH key only (password auth should stay disabled/unused) |
| hPanel | https://hpanel.hostinger.com/ |

## Local setup

The keypair is generated **locally on each developer's machine** and never committed to
this repo or shared over chat. To set up access:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/stylish_stoner_local -C "stylish-stoner-boutique-local"
```

Add the resulting `~/.ssh/stylish_stoner_local.pub` contents to hPanel under
**Đăng nhập vào SSH → Khóa SSH → Thêm khóa SSH**.

## Recommended `~/.ssh/config` entry

```
Host stylish-stoner-boutique
    HostName 46.202.197.97
    Port 65002
    User u773899306
    IdentityFile ~/.ssh/stylish_stoner_local
```

With this in place, connect with just:

```bash
ssh stylish-stoner-boutique
```

## Notes

- Only add SSH public keys generated on a machine you control; never transfer a
  private key generated elsewhere (e.g. a CI sandbox) onto a production/dev
  machine — generate fresh on the machine that will use it.
- If a key is ever suspected compromised, remove it immediately from hPanel's
  SSH Keys list and generate a replacement.
