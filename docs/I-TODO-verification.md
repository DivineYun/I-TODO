# I-TODO candidate verification

The candidate is not a formal release. CI: cargo check --locked --all-targets, cargo test --locked, cargo build --locked --release on Windows x64. Keep the original WinKit closed during testing (the global hotkeys and clipboard hook can conflict, despite distinct mutex and autostart registry identities); extract this ZIP in a separate writable directory, never over an existing WinKit installation. Test autostart only after verifying the I-TODO registry value.

Manual checks on Windows 11:
- Create, edit, delete, restore, complete, drag and reorder test tasks.
- Preferences → Todo list: change font family and size; choose 12, 24, 32, 48 DIP, preview, save; restart and verify.
- Close preferences without saving and confirm original typography returns. Reset defaults and verify default font + follow global size.
- Test mixed Chinese/English/Korean and long multiline text, narrower and wider windows, 100/125/150/200% DPI; verify edit dialog, list and history.
- Switch font and size without changing window pin/passthrough state; verify window layering, Win+D, hide/restore and tray.
- Verify previous configuration and task data using a COPY of a Data folder only.
- Clipboard and quick phrases remain on global font sizes. Test basic functions without modifying existing data.
- No release before Windows CI success and real desktop validation. 
