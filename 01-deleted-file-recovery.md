# Case Study: Recovering a Deleted File

**Objective:** Recover a deleted file from a practice disk image.

**Evidence:** practice.img (20 MB, FAT), created by me for practice.

**SHA-256 before analysis:**
`f83f533b8b2d9e71b1b4016534e0b0ea706e07192d07a36b50e9e2187e19057a`

**SHA-256 after analysis:**
`f83f533b8b2d9e71b1b4016534e0b0ea706e07192d07a36b50e9e2187e19057a`

**Tools:** mtools, Autopsy (Kali Linux)

## Steps
1. Created a FAT image, added secret.txt and deleted it.
2. Recorded the SHA-256 hash.
3. Added the image to Autopsy as a partition.
4. Opened File Analysis > All Deleted Files.
5. Ran a keyword search with the image loaded as a raw disk.
6. Verified the hash again.

## Findings
A deleted entry, `_ecret.txt` (23 bytes), was found.
Written: 2026-12-24 11:43:04 (EST, as displayed by Autopsy).

Content: "secret meeting at 6 pm"

A keyword search for "meeting" (ASCII, case sensitive) found
one hit in unit 116.

## Conclusion
The deleted file was recovered, and the matching hashes show
the image was not altered during analysis.

## Limitations
A small test image with one file. Real cases may involve
overwritten or fragmented data.

## Screenshots
![Deleted file in Autopsy](kali.png)
![Keyword search hit](kali3.png)
![Hash verification](kali5.png)
