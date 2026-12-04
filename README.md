Vista x64 UEFI boot screen - beta 1
==================================

Brings back the Windows Vista boot animation, the text-mode screen and readable blue screens when Vista x64
boots through UEFI class 3 with a int10h handler (Uefiseven\flashboot needed)

Normally, the screen stays black until the graphics driver loads,
and a blue screen is just a black screen with a reboot. Vista x64 draws all of
these with VGA routines that are built into ntoskrnl.exe itself (not
bootvid.dll), and they write to legacy 640x480 16-colour VGA memory that UEFI
class 3 machines no longer have.

ntkrnlfb.exe is ntoskrnl.exe 6.0.6003.20555 with those routines redirected to
the linear framebuffer the UEFI GOP leaves on the Intel GPU. The 640x480 screen
is kept in memory and drawn scaled to a 4:3 area in the middle of the panel.

NOTE: unofficial mod. Use at your own risk. Your original
ntoskrnl.exe and boot entry are never changed, so you can always go back.
<img width="1031" height="517" alt="image" src="https://github.com/user-attachments/assets/ccfc4a7a-ec89-4cbb-af63-fd7235a834e1" />


REQUIREMENTS
------------
- Windows Vista x64 SP2 with ntoskrnl.exe 6.0.6003.20555, exactly this file:
    SHA1 723e9810f9a2beef9ce3ec0cd1e4673fca740bf5
  (Install.cmd checks this and refuses anything else.)
(I used this iso for the mod: https://archive.org/details/windows-vista-with-extended-kernel-v-10262021-wim)
- Intel integrated graphics, 6th - 10th gen
- If you use the Intel UHD Graphics Vista driver package: its fixed
  pwp_ntos.exe is needed, otherwise the Intel driver falls back to Standard
  VGA on this boot entry. Install.cmd warns you if it is missing.


INSTALL (From WinPE or Live)
-------
1. Keep Install.cmd and ntkrnlfb.exe in the same folder.
2. Double-click Install.cmd and allow the admin prompt
   (or right-click > Run as administrator).
3. It will:
   - check ntkrnlfb.exe and your ntoskrnl.exe,
   - copy ntkrnlfb.exe to C:\Windows\System32,
   - add a boot menu entry "Windows Vista - GOP boot screen" (a copy of the
     entry you booted from, using ntkrnlfb.exe),
   - make sure the boot menu is shown for at least 3 seconds (sets it to 10
     if it was shorter),
   - ask whether the new entry should be the default.
4. Restart, pick "Windows Vista - GOP boot screen", then press F8 and choose
   "Disable Driver Signature Enforcement". The modified kernel is not signed,
   so this is needed on every boot of that entry. You may also enter
bcdedit /set {your-id(found in bcdedit /enum)} testsigning on , to avoid f8.

If the new entry ever hangs or shows a black screen, power off and pick your
normal entry.

Running Install.cmd again is safe: it re-uses the existing entry.
The rest of the info from here is technical info from Claude.

UNINSTALL
---------
Boot your normal entry, then run Uninstall.cmd. It deletes the boot entry,
switches back any entry you pointed at ntkrnlfb.exe by hand, and deletes
C:\Windows\System32\ntkrnlfb.exe.

Claude AI was used to make the mod, and I used a Dell Latitude 5500 to test it.
Not guarunteed to work on all devices.
