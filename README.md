Windows Vista / 7 UEFI Boot Screen Patcher
============================================

Brings back the Windows Vista boot animation, text-mode screens, and readable
blue screens (BSODs) when Vista x64 boots through UEFI Class 3 (e.g., with
UefiSeven or FlashBoot).

Normally, the screen stays black or garbled until the graphics driver loads,
and a blue screen appears as a black/red line before rebooting. Vista
draws these using VGA routines built directly into ntoskrnl.exe, which write
to legacy 640x480 16-color VGA memory that UEFI Class 3 machines no longer have.

<img width="510" height="278" alt="Vista Boot Animation" src="https://github.com/user-attachments/assets/b001a187-c2cb-4629-a0b8-99f1ff7c38bc" />


How It Works
------------
This tool patches the ntoskrnl.exe on your Vista/7 drive. It locates the 9
boot-video routines by their code patterns, adds two new sections containing a
small framebuffer drawing engine, and redirects each routine into it.
Everything is drawn to the linear framebuffer left by the UEFI GOP. The
640x480 screen is kept in memory and drawn scaled to a 4:3 area in the center
of the display, and the kernel's PE checksum is updated afterward.

If a kernel is unsupported (any of the 9 routines is not found exactly once)
or is already patched, no changes are written.

NOTE: Unofficial mod. Use at your own risk. Secure boot most likely wont work with this.

Prerequisites
-------------
- OS Target: Windows Vista SP1+ / Windows 7 x64
  RTM/LH is untested. Windows PE / boot.wim is also supported.
- Environment: Must be run from 64-bit Windows PE or a separate Windows
  installation.
- UEFI Mode (CSM off / Class 3)

Install Steps (GUI)
-------------------------------------
Run ``UefiBootScreen.exe`` and follow the on-screen steps. 
The GUI handles everything automatically—including direct patching, 
creating a separate boot menu entry, and displaying live patch logs and kernel status.

<img width="782" height="522" alt="GUI Screenshot" src="https://github.com/user-attachments/assets/21e3a92f-1947-4d5f-aa17-d3bcf17f2733" />


Install Steps for Command Line (Existing Installation)
-------------------------------------
1. Keep PatchKernel.cmd, RestoreKernel.cmd, and GopPatch.exe in the same folder.
2. Open Command Prompt (the script will automatically request Administrator
   rights if needed).
3. Choose one of the two patching modes below (replace D with your actual
   Vista drive letter):

   Option A - Direct Replacement:
    ``PatchKernel.cmd D``

   Renames ntoskrnl.exe to ntoskrnl.orig.exe and writes the patched kernel as
   ntoskrnl.exe. If anything fails, the original kernel is restored.

   Option B - Dual-Boot Kernel:
    ``PatchKernel.cmd D fb``

   Writes the patched kernel as ntkrnlfb.exe instead. To boot it, copy your
   existing Vista boot entry and point it to the new kernel:
     bcdedit /copy {your-id} /d "Windows Vista (GOP Boot)"
     bcdedit /set {new-id} kernel ntkrnlfb.exe

4. Enable Unsigned Kernel Booting:
   Because the patched kernel is unsigned, restart into Vista, press F8, and
   select "Disable Driver Signature Enforcement" on every boot.

   To avoid pressing F8 each time, disable integrity checks on your Vista boot
   entry (find its identifier with `bcdedit /enum`):
     bcdedit /set {your-id} nointegritychecks on
   (You can also add `testsigning on` if needed.)

Install Steps for Command Line (WIM Images)
--------------------------
PatchKernel.cmd also accepts a mounted image folder (replace C and F with your
actual drive letters):

     dism /mount-wim /wimfile:F:\sources\boot.wim /index:2 /mountdir:C:\mnt
     PatchKernel.cmd C:\mnt
     dism /unmount-wim /mountdir:C:\mnt /commit

Repeat this for each index of install.wim you want to patch. For installation
media, enable `nointegritychecks` (and/or `testsigning`) in the media's BCD
stores (`\efi\microsoft\boot\bcd` and `\boot\bcd`) using `bcdedit /store`, or
press F8 during boot.

Uninstall
---------
The GUI app has restore options or you can use command line below

Run RestoreKernel.cmd using the same argument you used to patch:

     RestoreKernel.cmd D          Restores ntoskrnl.orig.exe back to ntoskrnl.exe
     RestoreKernel.cmd D fb       Deletes ntkrnlfb.exe (also remove its boot entry
                                  with `bcdedit /delete {new-id}` or it will fail
                                  with error 0xc000000f)
     RestoreKernel.cmd C:\mnt     Restores the original kernel in a mounted image

Credits & Compatibility
-----------------------
Developed with the assistance of Claude AI, not guaranteed to work on all hardware configurations.

Thanks! PBX Software
www.powerblastx.com\software


<img width="320" height="136" alt="PBX Software Logo" src="https://github.com/user-attachments/assets/0e64d650-b796-4fd3-ab00-adeaebc299c2" />


