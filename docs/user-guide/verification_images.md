# Verification Images

A ballot image audit reads the images the voting system made when it scanned the paper ballots.
Verification images check that those images are true to the paper.

A random sample of batches is scanned again, on a commercial off-the-shelf (COTS) scanner,
with only the scanner maker's own software. AuditEngine then compares each verified batch with
the voting system's images of the same batch, sheet by sheet.

!!! note
    This page describes the process as designed. Parts of the batch comparison are still being built.

## What the comparison shows

For each batch in the sample, AuditEngine reports:

- The number of sheets in the verification images, and in the voting system's images of that batch.
  They must be equal.
- For each sheet, the votes read from its verification image, and the votes read from the voting system's image of the same sheet.
  They must agree in every contest.
- For each sheet, the votes in the Cast Vote Record (CVR), where the CVR lists the batch.

The two images of a sheet are read by the same software, with the same map of the ballot styles.
So any difference points to one sheet. That sheet can then be pulled from the batch and looked at by eye.

A whole batch is compared, every contest on every sheet.
A hand tally of the same batch usually covers only some contests, and takes much longer.

## Choosing the batches

- Draw the batches in public, from the list of all batches, for example with ten-sided dice.
- The batches drawn for a manual tally, such as the 1% manual tally in California, can be used.
  The same paper is then handled once, for both.
- Keep the seals of each drawn batch intact until it is scanned.
- Scan each batch in the order its sheets are stored. That is the order the voting system scanned them.

## Equipment

Any production document scanner that scans both sides in one pass, with an automatic document feeder, can be used.
The Canon imageFORMULA DR-G2000 series, the DR-G2140, DR-G2110 and DR-G2090, is a good choice.
It scans 200 to 290 images a minute, holds 300 to 500 sheets, and stops when two sheets feed together.
Clear Ballot's voting system uses scanners of this kind, so an election office may already have one.
The [ScanEngine App](scanengine.md) page lists other suitable scanners.

Use the software that comes with the scanner, such as Canon's CaptureOnTouch.
No AuditEngine software runs on the scanning computer.
So there is no question that AuditEngine could change an image as it is made.
And the election office has no new software to approve for its secure area.

Ballots up to 17 inches long feed as a stack on the DR-G2000 series.
Longer ballots need the scanner's Long Document Mode, and are fed by hand, one at a time.

## Scanner settings

| Setting | Value |
| :------ | :---- |
| Sides | Both sides, duplex |
| Color | Black and white |
| Resolution | 200 dpi, or the resolution of the voting system's images |
| File type | PDF, one file for all pages of a batch |
| Compression | CCITT Group 4, if the software offers it |
| Double feed detection | On, by the ultrasonic sensor |
| Blank page skip | Off |
| Deskew, rotation, auto crop | Off |
| Image enhancement | Off: color drop-out, background removal, text thickening, hole removal |
| Searchable PDF, compact PDF | Off |

Blank page skip must be off. Every sheet has two sides in the file, even a blank back.
Otherwise the fronts and backs can no longer be paired.

Black and white images with CCITT Group 4 compression are small, about 70 KB for each side of a ballot.
They are also what most voting systems make.

## One file for each batch

- Save each batch as one PDF file. It holds every side, in scan order: front, back, front, back.
- Name the file by the batch ID the voting system uses. No other text, no spaces.
- If many batches are scanned in one run, put a patch code sheet in front of each batch.
  CaptureOnTouch then starts a new file at each patch code sheet, and leaves the patch code sheet out of the images.
- Put the PDF files of a session in one ZIP file. Use the standard ZIP format, not 7z.

For example, for Dominion batches:

    00035_00177.pdf
    00035_00178.pdf
    00112_00004.pdf

## Procedure

1. Draw the batches in public. List them, with the number of sheets each should hold.
2. Bring each batch, still sealed, to the scanner. Record the seal number.
3. Open the batch. Put a patch code sheet in front of it, and load it into the feeder.
4. Scan it with the settings above.
5. Check that the file has exactly twice as many pages as the batch has sheets.
   If not, find the cause, such as a double feed or a jam, and scan the batch again.
6. Compute the SHA-256 hash of each file at once. On Windows, run `Get-FileHash <file>` in PowerShell.
7. Return the sheets to their container in the same order, and seal it again. Record the new seal number.
8. At the end of the session, print the list of files with their hashes, and have the observers sign it.
9. Upload the ZIP file, the signed hash list and the log of the session to AuditEngine.

The log of the session lists, for each batch: its ID, the number of sheets, the seal numbers,
the times of scanning, and any rescan with its reason.

## Hashes

The hash of each PDF file, taken at the scanner, shows that the file was not changed afterwards.

A PDF file wraps its images in other data.
The same images can be wrapped in different ways, which gives a different hash for the whole file.
So AuditEngine also records the hash of each image inside the file.
Those hashes stay the same if the file is ever repacked.

## Dominion systems

Dominion keeps track of batches.
Each Dominion ballot ID names its tabulator and its batch, as in 00035_00177_000012, the twelfth ballot of batch 177 on tabulator 35.
The CVR lists the tabulator and batch of every ballot.
So a drawn batch can be found both in storage and among the images, and compared sheet by sheet.

## ES&S systems

ES&S systems make batch comparison hard.

When an ES&S system reads the ballots, from the media of a precinct scanner or at a central scanner,
it assigns its own ballot IDs. The images and the CVR do not record which media or which batch each ballot came from.
The system's audit log may record each session, but that does not tie each ballot image to a batch.
So a batch of paper can be drawn, but its sheets cannot be found among the images by their IDs.

There is no complete answer yet. The approaches under study are:

- Record, at the time of the original scan, the batch and the range of ballot IDs it was given, if the system shows them.
- Match each verification sheet to its voting system image by its content, its ballot style and its votes,
  among the images of the same precinct.
- Compare the totals of a precinct instead of sheets, where the verified batches hold a whole precinct.
  This is a weaker check.

Talk with us about your ES&S system before planning verification images.
