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

## Follow-up user acceptance fixes
- In General & Appearance below global font size, open Todo font family and size. Drag the thumb to both ends and click the track; no font should change until a row is explicitly clicked. Wheel scrolling remains supported. Test mouse release outside, Escape and capture loss.
- Chinese-named and Chinese-capable font families precede Latin-only fonts, including English-named CJK fonts. Actual installed fonts determine the list.
- Drag either bottom corner in normal and pinned modes. Left grip keeps right edge fixed so a widget near the right screen edge can widen left. Verify geometry survives restart and passthrough still disables resizing.
