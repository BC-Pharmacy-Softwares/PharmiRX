# WinRx Pharmacy V10 installer analysis

The input is a 241,128,736-byte Windows x86 GUI executable built around the Gentee launcher. The embedded installer configuration is consistent with CreateInstall. The SHA-256 of the input is `ecbaea8e185cf5ebf887bda872b363f8a2e7fb7e7e392c2992e51565b8eff173`.

## Launcher

The PE entry point is `0x401d20` and the installer's WinMain starts at `0x4018d0`. The launcher uses its own path to check the file size against the size recorded in its header. It locates two compressed blocks in the mapped `.gentee` section. The first starts at file offset `0x4000` and expands to a 61,440-byte Windows DLL. The second starts at `0xa930` and expands to 117,081 bytes of Gentee bytecode beginning with the `GE` signature.

In simplified pseudocode:

```text
check the executable's file size
find or create genteert.dll in the Windows temp directory
    use C:\temp as a fallback if creation fails
decompress the embedded GE program into memory
load the runtime DLL and initialize Gentee
verify the GE signature
hand the program to gentee_load
deinitialize, unload the runtime, and attempt to delete the temporary DLL
exit with the script's result
```

The launcher was disassembled with objdump. The two embedded blocks were recovered by emulating only its LZGE decoder at `0x4012b0`, with memory-allocation stubs. The Windows installer entry point and the recovered script were never run. The published [Gentee launcher source](https://www.gentee.com/source/src/projects/launcher/launcher_c.htm) corroborates the control flow.

## Installer configuration

The recovered strings identify Applied Robotics Inc., the product name WinRx Pharmacy, and the default destination `C:\WinRx`. They show a desktop shortcut targeting `WinRxPharmacy.exe`, an uninstall executable and INI file, and the silent-install argument `-silent`. File and command strings reference Arial Narrow fonts, `mswinsck.ocx`, Windows' `regsvr32.exe`, `AUTOMED.dll`, and several BBox libraries. These strings describe setup configuration and code paths. The analysis did not observe which paths run during a real installation.

## Remaining application payload

The large appended data begins at file offset `0x1f000`. Neither tested version of 7-Zip recognized the setup as an archive, and a scan for DOS headers pointing to a valid PE signature found only the outer launcher. The appended payload remains unextracted. The installed application and its internal behavior have therefore not been decompiled or verified. The vendor's [CreateInstall Setup Extractor](https://www.createinstall.com/help/setup-extractor.html) is the next extraction route to test on Windows.

## Custom prescription labels

The recovered setup strings contain installer UI labels. They provide no evidence of a prescription label designer, editable label templates, or printer configuration. Determining whether WinRx supports custom layouts requires inspecting the installed application and its companion files for template formats, layout settings, and print entry points.
