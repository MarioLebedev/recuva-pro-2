<h1 align="center">Recuva Pro 2 - Data Recovery and Drive Care Utility on Windows 10/11</h1>

<p align="center"><i>Recuva Pro 2 is a Windows utility for recovering deleted files, wiping sensitive data securely, and keeping an eye on drive health. It is aimed at home users and small offices that need to rescue files after an accidental delete, a formatted drive, or a failing disk.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1668b0?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Recuva Pro 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://mariolebedev.github.io/recuva-pro-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Recuva Pro 2

Recuva Pro 2 is a data recovery and drive maintenance program from Piriform, the same company behind CCleaner. Unlike basic undelete tools that only look at the file table, it also performs a deep scan that reads raw sectors to reconstruct files whose entries are gone. It pairs that recovery engine with secure wiping and S.M.A.R.T. health monitoring, so one program covers rescue and prevention.

The program was built for the everyday Windows situation where something important disappears: a folder emptied by mistake, a camera card formatted too early, a USB stick that stopped mounting, or a laptop drive that is starting to click. It sits alongside backup software rather than replacing it, handling the cases where the backup is missing or out of date and you need to get files back from the disk itself.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.5 GHz | Quad-core 2.5 GHz or faster |
| RAM | 2 GB | 8 GB |
| Network | Internet for activation | Broadband connection |
| Storage | 100 MB free for install | 500 MB free plus a separate recovery target drive |
| Product-specific | Administrator rights for raw disk access | A second physical drive to hold recovered files |

## What It Does

* Scans deleted files using both a fast file-table pass and a slower deep sector scan.
* Recovers documents, photos, videos, archives, and email files to a drive you choose.
* Wipes files, folders, or free space so deleted data cannot be restored by recovery tools.
* Searches for lost or deleted partitions on a disk and lists what it finds.
* Reads S.M.A.R.T. attributes from drives and flags warnings such as reallocated sectors or rising temperature.
* Filters scan results by file type, path, size, or date to narrow down what you are looking for.
* Previews recoverable images and documents before you commit to restoring them.

## Why It's Useful

The most common case is simple: you delete a folder, empty the Recycle Bin, and only then realize a file inside mattered. Recuva Pro 2 can usually bring it back within minutes, and the deep scan option covers the harder situation where the file table has already been overwritten. Doing this by hand is not realistic, and most free undelete tools stop at the easy cases.

There is also the hardware side. A drive that is about to fail often gives warnings long before it dies, and those warnings live in S.M.A.R.T. data that Windows does not surface in a readable way. Recuva Pro 2 shows that data in plain terms, so you can copy files off a drive before it stops responding rather than after.

Finally, secure wiping matters when you sell or hand down a machine. Formatting a drive does not remove the data, and anyone with a recovery tool can pull old files back. Wiping through Recuva Pro 2 overwrites the sectors so the files are gone for good, which is the same operation the recovery engine performs, run in reverse.

## Getting Started

1. Download the installer from the vendor page, run it, and accept the default install location.
2. Launch Recuva Pro 2 from the Start menu; the first screen is the wizard, which you can skip once you know the layout.
3. Open Options > General and set the recovery output folder to a path on a different physical drive than the one you are scanning.
4. Choose the drive or folder to scan, pick the file types you want, and start with the standard scan before trying deep scan.
5. Review the results list, tick the files you need, and press Recover to write them to the output folder.
6. Open the output folder in File Explorer to confirm the recovered files open correctly.

## Common Tasks

**Recover files deleted from a USB stick.** Plug in the stick, select it as the scan target, and run the standard scan first. If the files do not appear, run deep scan and let it finish before recovering anything to a different drive.

**Wipe a drive before selling a laptop.** Open the wipe tool, choose the drive or just the free space, pick an overwrite pass count, and confirm. The operation cannot be undone, so check the target twice before starting.

**Check whether a failing drive is worth keeping.** Select the drive in the health view and read the S.M.A.R.T. attributes. Rising reallocated sector counts or pending sectors mean you should copy data off now rather than later.

**Find a partition that disappeared after a reinstall.** Run the lost partition search against the physical disk, review the candidate partitions it lists, and recover files from the one that matches the old layout.

## FAQ

### Does Recuva Pro 2 work on SSDs as well as hard drives?

Yes, though results differ. TRIM on modern SSDs often clears deleted data quickly, so recovery success is lower than on mechanical drives. Deep scan can still find some files, but the sooner you run it after deletion, the better.

### Can I recover files to the same drive I am scanning?

It is possible but not recommended. Writing new data to the source drive can overwrite the very sectors holding the files you want, so always pick a different physical drive as the output folder.

### What happens if I wipe a file by mistake?

Wiping is permanent and cannot be reversed by Recuva Pro 2 or any other tool. The overwrite passes replace the original data, which is the point of the feature. Keep backups of anything you might need before running a wipe.

### Does the health monitor run in the background?

It checks drives when you open the health view and can be set to alert on threshold changes. It does not replace a full monitoring suite, but it catches the common warning signs on the drives attached to your PC.

## Notes

Recuva Pro 2 is a product of Piriform Software Ltd. Windows is a trademark of Microsoft Corporation. Feature availability and drive support can differ between releases, so check the vendor documentation for the version you install.