# Codex encrypted backup

This repository stores an encrypted backup of `C:\Users\zhangyuanzhao\.codex`.

The backup archive is tracked with Git LFS. Keep the decryption password outside
the repository.

## Restore on another Windows computer

1. Clone this repository.
2. Install Git LFS and run `git lfs pull`.
3. Combine the split encrypted parts:

   ```powershell
   Get-Content -Encoding Byte -ReadCount 0 .\parts\codex-backup.tar.enc.part-* |
     Set-Content -Encoding Byte .\codex-backup.tar.enc
   ```

4. Verify checksums if `sha256sum` is available:

   ```powershell
   sha256sum -c .\SHA256SUMS.txt
   ```

5. Decrypt and extract with Git for Windows:

   ```powershell
   $env:CODEX_BACKUP_PASSWORD = "paste-password-here"
   D:\Git\Git\mingw64\bin\openssl.exe enc -d -aes-256-cbc -pbkdf2 -pass env:CODEX_BACKUP_PASSWORD -in .\codex-backup.tar.enc -out .\codex-backup.tar
   tar -C C:\Users\<your-user> -xf .\codex-backup.tar
   Remove-Item Env:\CODEX_BACKUP_PASSWORD
   ```

The encrypted file is intended to contain the full `.codex` directory, including
settings, skills, sessions, logs, and local state.
