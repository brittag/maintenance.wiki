| Aspect | Info |
|-|-|
| Context | Personal device |
| Date started | 2024-10 |
| Date finished | 2024-10 |
| Status | Complete |
| Summary of outcome | Success |

## Background

Household had an an old HP laptop that needed to go to e-waste recycling.

## Problem

We needed to erase files with personal information before sending the laptop to recycling, but it couldn't boot into Windows (it kept turning itself off during the boot process).

## Approach

On a working Mac laptop:

1. Find and plug in a USB flash drive that is ok to wipe (any size, don't need much storage for this)
1. Use the built-in Disk Utility application to format the USB key as FAT
1. Download [DBAN (Darik's Boot and Nuke)](https://dban.org/) in ISO format
1. Install [UNetbootin](https://unetbootin.github.io/) on the Mac
1. Use UNetbootin to put the DBAN image on the USB key
1. On the USB key, [fix DBAN using these instructions from the UNetbootin issue tracker](https://github.com/unetbootin/unetbootin/issues/97)

Then, on the old HP laptop:

1. Put USB key in old laptop
1. Turn it on
1. Immediately upon boot, press F10 to enter the BIOS
1. Go to the boot order configuration menu and make USB first
1. Reboot
1. Use DBAN to fill the hard drive with zeroes (this is the fastest method, and [it's sufficient](https://security.stackexchange.com/questions/10464/why-is-writing-zeros-or-random-data-over-a-hard-drive-multiple-times-better-th/10474#10474))

## Outcome

This worked. Took the wiped laptop to the local Best Buy, which has [an e-waste recycling program](https://www.bestbuy.com/site/services/recycling/pcmcat149900050025.c?id=pcmcat149900050025).

## Next steps

None