# Image Verification

A ballot image audit reads the images the voting system made when it scanned each sheet.
Image verification checks that those images are true to the sheets.

There are several ways to verify the images. All are faster and cost less than a 1% manual tally.
They are compared in the [Migration plan](#migration-plan) and described in [Ways to verify the images](#ways-to-verify-the-images).

Most of this page describes one of them, the independent scan of batches.
A random sample of batches is scanned again, on a commercial off-the-shelf (COTS) scanner,
with only the scanner maker's own software. AuditEngine then compares the images of each verified batch with
the voting system's images of the same batch, sheet by sheet.

## Migration plan

An audit can look at the paper, at the images, or at both.
The table compares the approaches, from a hand audit of paper alone to image verification.

| Approach | Paper ballot inspection | Image audit | Evaluation | Cost and speed |
| :------- | :---------------------- | :---------- | :--------- | :------------- |
| Hand paper audit | PBHT or RLA | None | Hard to cover all contests, and to sample from all batches. | High cost, slow. |
| BIA only | None | BIA, all contests | An independent tabulation, reconciled with the CVR. If the images were altered, it would not detect it. | Lowest cost, fastest. |
| Hand paper audit and BIA | PBHT or RLA | BIA, all contests | Compares the hand tally with the image audit, per batch or per ballot. It verifies the images on a sampling basis, so the percentage can be lower. | High cost and slow, but thorough. |
| Scan paper and BIA | An independent scan of a percentage of batches, or of all RLA samples, and one batch tallied by hand | BIA, all contests, and image verification | Verifies the images sheet by sheet in the scanned batches. | Low cost. About 100 to 200 times faster per sheet than a hand tally. See [Time per sheet](#time-per-sheet). |
| Random image comparison and BIA | Bernoulli sampling of images during scanning, as snapshots | BIA, all contests | No new equipment, but Bernoulli sampling is a new procedure. | Low cost, faster than a hand audit. |

- BIA is a ballot image audit, such as AuditEngine performs.
- PBHT is a percentage batch hand tally. It counts a fixed percentage of batches by hand, as in a fixed percentage audit (FPA).
- RLA is a risk-limiting audit.
- CVR is the Cast Vote Record.

## Ways to verify the images

### Using an audit of the paper

An audit that looks at the paper can also verify the images.
A ballot image audit first retabulates 100% of the images, in every contest.
Its result for each batch or ballot is then compared with the hand count of the same batch or ballot.

- A manual tally by batch, such as California's 1% manual tally, works if each batch tallied can be found in the voting system's reports and among the ballot images.
  The totals of each batch are then compared with the image audit's totals for that batch.
- A risk-limiting audit works if each sampled ballot can be found among the images by its ballot ID.
  The votes the audit staff read on each sampled ballot are then compared with the image audit's result for that sheet.
  The staff must record those votes, with a snapshot of each ballot.

This closes the loop.
The images are checked to the same extent as the paper audit is complete.
If the paper audit is accepted as adequate, the image audit verified by it is adequate too.

### Scanning the drawn batches

The batches drawn for a manual tally need not be tallied by hand.
They can be scanned instead, on scanners that are not part of the voting system and have no connection to it.
AuditEngine reads those images and gives a result for each batch.
It compares that result with the voting system's images and results for the same batch, sheet by sheet.
So the sample checks the image audit of 100% of the ballots and contests.

Scanning takes about 3 seconds a sheet, with all handling.
A batch tallied by hand takes a team of three people 16 to 30 hours or more.
See [Time per sheet](#time-per-sheet).

At least one drawn batch is also tallied by hand.
That checks the verification scans, which in turn check the voting system.

This is close to what election offices already do.
Many already have COTS scanners and the software that comes with them.

### Sampling sheets from the original scan

Sheets of the original scan can be drawn at random and compared with the images the voting system made.
This is Bernoulli sampling, described in [Bernoulli Ballot Polling](https://arxiv.org/abs/1812.06361).
It gives samples like those of a risk-limiting audit.

Each comparison must leave a record. A statement that all sheets matched is not enough.
For example, staff can photograph each drawn sheet with a phone and enter its ballot ID.
The image of that sheet is then found later by its ID, and the match can be checked by anyone.

#### How many sheets

The paper uses its sample to recount the votes, which needs most of the ballots when a margin is small.
Here each sampled sheet is compared with its image instead, which needs far fewer.

An altered image can move a contest's margin by at most two votes.
So to change the winner of a contest with a margin of 1%, at least half of 1% of the images must be altered.
If about 600 sheets drawn at random all match their images, the chance of missing that is under 5%.
In general, the sample is about 6 divided by the margin: 300 sheets at a 2% margin, 1,200 at 0.5%.

The number depends on the margin, not on the size of the election.
So the rate is the number of ballots divided by the sample.
For 100,000 ballots and a 1% margin, that is about one ballot in every 170 scanned, or about one in each batch of 200.
A rate of one in 20,000 would give only 5 sheets for that election, too few to confirm any outcome.

Where each ballot has more than one sheet, multiply the sample by the number of sheets.
A contest is on only one sheet of each ballot, so its margin is spread over more sheets.
The rate for each sheet scanned stays the same, because there are as many more sheets to scan.

One sample checks every contest on the sampled sheets.
The narrowest margin sets its size.

#### Choosing the sheets

The voting system must not know which sheets are chosen.
This is the inspector game of game theory.
Anyone who might alter images can be assumed to know the rule for choosing.
So a rule they can predict, such as the first or last sheet of each batch, can be avoided.

Stopping the scanner at random to pull a sheet does not meet this.
The scanner knows where it stopped, and altered software could show and keep the true image for that sheet.
Instead:

- Compare each sheet with the images as delivered after scanning, and hashed. Never compare it with the scanner's screen.
- Draw the sheets after the images are delivered, so the choice cannot affect them.
  Where the scanner prints an ID on each sheet as it scans, this is simple.
  A sheet is drawn from storage, its ID is read from the paper, and its image is found by that ID.
- Without printed IDs, a sheet is drawn from a sealed batch by counting to a random position, as in a risk-limiting audit.
  A miscount compares the wrong sheet, so a mismatch is first checked against the sheets next to it.
- Draw the positions in public, with dice, after the batches are scanned.
- Keep the photos and the positions sealed until the images are delivered and hashed.

## Time per sheet

These times were measured in San Diego County.

| Method | Time per sheet | Source |
| :----- | :------------- | :----- |
| Hand tally, 2010 | About 5 minutes | A precinct of 200 ballots took about 16 hours: 14 hours of tallying and 2 hours of overhead. On the video, the tallying alone took 255 seconds a sheet. See [the 2010 manual tally](https://copswiki.org/Common/M1903). |
| Hand tally, 2026 | About 10 minutes | Timed by observers of the 2026 manual tally. |
| Scan on a production document scanner, 2026 | About 3 seconds | Each operator took about 12 minutes for a batch of 240 sheets. See [Equipment](#equipment). |

So scanning a sheet is about 100 to 200 times faster than tallying it by hand.

- The hand tally times assume that no batch is tallied again.
  A batch whose totals do not agree is tallied again, sometimes several times.
- Each batch also needs its totals added up and checked.
  In 2010 that took about 27 minutes to total the contests and 20 minutes to check the results.
- A ballot with more contests takes longer to tally.
  A ballot with a single contest can be sorted into stacks and counted, which is much faster.

## What the comparison shows

For each batch in the sample, AuditEngine reports:

- The number of sheets in the verification images, and in the voting system's images of that batch.
  The verified batch must not have more sheets than the voting system's batch.
  It may have fewer, if a sheet jammed or could not be scanned. The rest are still compared, and each missing sheet is listed.
- For each sheet, the votes read from its verification images, and the votes read from the voting system's images of the same sheet.
  They must agree in every contest.
- For each sheet, the votes in the Cast Vote Record (CVR), where the CVR lists the batch.

Both sets of images are read by the same software, with the same map of each ballot style.
So any difference points to one sheet. That sheet can then be pulled from the batch and looked at by eye.

Every contest on every sheet of a batch is compared.
A hand tally of the same batch usually covers only some contests, and takes 100 to 200 times longer per sheet.

## Choosing the batches

- Before the draw, publish a report of every batch, with the totals of every contest in each batch.
  It is the reference for the whole election, not only for the batches drawn.
  A total cannot then be changed to match a batch once it is drawn.
- Draw the batches in public, from the list of all batches, for example with ten-sided dice.
- The batches drawn for a manual tally, such as the 1% manual tally in California, can be used.
  The same sheets are then handled once, for both.
- Tally at least one drawn batch by hand, to check the verification scans.
- Keep the seals of each drawn batch intact until it is scanned.
- Scan the sheets of each batch in the order they are stored. That is the order the voting system scanned them.

## Equipment

Any production document scanner that scans both sides of a sheet in one pass, with an automatic document feeder, can be used.
The Canon imageFORMULA DR-G2000 series, the DR-G2140, DR-G2110 and DR-G2090, is a good choice.
It makes 200 to 290 images a minute, holds 300 to 500 sheets, and stops when two sheets feed together.
It is a popular scanner, so an election office may already have one.

![The Canon imageFORMULA DR-G2140 production document scanner](../images/image_verification/canon_dr_g2140.png)

*The Canon imageFORMULA DR-G2140.*

The [ScanEngine App](scanengine.md) page lists other suitable scanners.

Use the software that comes with the scanner, such as Canon's CaptureOnTouch.
No AuditEngine software runs on the scanning computer.
So there is no question that AuditEngine could change an image as it is made.
And the election office has no new software to approve for its secure area.

Sheets up to 17 inches long feed as a stack on the DR-G2000 series.
Longer sheets, such as 18-inch sheets, need the scanner's Long Document Mode.
Canon's manual says to feed sheets by hand, one at a time, in that mode.
Whether the feeder takes a stack of longer sheets is not yet known.
Test it with real sheets before planning the scan.

![A scanning team making ballot images on six desktop scanners](../images/image_verification/san_diego_six_scanners.webp)

*A scanning team making ballot images using Canon DR-G21xx series duplexing scanners in San Diego, 2026.*

In the video this photo comes from, each operator took about 12 minutes for a batch of 240 sheets.
That is about 3 seconds a sheet.
The DR-G2000 series feeds 100 or more sheets a minute, so most of that time goes to handling the sheets.

## Scanner settings

| Setting | Value |
| :------ | :---- |
| Sides | Both sides, duplex |
| Color | Black and white |
| Resolution | 200 dpi, or the resolution of the voting system's images |
| File type | PDF, one file for all images of a batch |
| Compression | CCITT Group 4, if the software offers it |
| Double feed detection | On, by the ultrasonic sensor |
| Blank page skip | Off, preferably |
| Deskew, rotation, auto crop | Off |
| Image enhancement | Off: color drop-out, background removal, text thickening, hole removal |
| Searchable PDF, compact PDF | Off |

With blank page skip off, each sheet has two images in the file, one for each side, even when the back is blank.
That keeps the images of each sheet together in a fixed order.

Black and white images with CCITT Group 4 compression are small, about 70 KB for each side of a sheet.
They are also what most voting systems make.

## How the images may be laid out

AuditEngine takes the images as they come:

- One image for each side, front then back. This is what most scanners make.
- Fronts only, where the scanner leaves out the backs.
- Both sides of a sheet joined in one image, side by side, as below.
  Joined images have the advantage that the front and back of each sheet stay together.

![One sheet, its front on the left and its back on the right, in one image](../images/image_verification/side_by_side_sheet.png)

*One hand-marked sheet from Tarrant County, Texas, 2020, as the county provided it: front on the left, back on the right, in one image.*

AuditEngine tells the front of each sheet from its back, and turns and aligns each image itself.
So the scanner needs no rotation or deskew of its own.

## One file for each batch

- Save the images of each batch as one PDF file, in scan order.
- Name the file by the batch ID. For Liberty Vote (formerly Dominion Voting Systems), use the voting system's batch ID.
  For other systems, use the label of the batch in storage. No other text, no spaces.
- If many batches are scanned in one run, put a patch code sheet in front of each batch.
  CaptureOnTouch then starts a new file at each patch code sheet, and leaves its image out of the file.
- Put the PDF files of a session in one ZIP file. Use the standard ZIP format, not 7z.

For example, for Liberty Vote batches:

    00035_00177.pdf
    00035_00178.pdf
    00112_00004.pdf

## Procedure

1. Draw the batches in public. List them, with the number of sheets each should hold.
2. Bring each batch, still sealed, to the scanner. Record the seal number.
3. Open the batch. Put a patch code sheet in front of it, and load its sheets into the feeder.
4. Scan it with the settings above.
5. Check that the file has exactly two images for each sheet in the batch.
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

## Liberty Vote systems

Liberty Vote, formerly Dominion Voting Systems, keeps track of batches.
Liberty Vote names the images of each sheet by its tabulator, batch and sequence number, as in 00035_00177_000012,
the twelfth sheet of batch 177 on tabulator 35. The CVR lists the tabulator and batch of each record.
So a drawn batch can be found both in storage and among the images, and compared sheet by sheet.

## ES&S systems

ES&S systems do not keep track of batches.

When an ES&S system reads the scanned images, from the media of a precinct scanner or from a central scanner,
it assigns its own ID to each image. The images and the CVR do not record which media or which batch each sheet came from.
So a batch of sheets can be drawn and scanned, but its images cannot be found among the voting system's images by their IDs.

Without batches, it is not feasible at present to match arbitrary batches with their images in ES&S systems.
To make auditing possible, sort the ballots by precinct before drawing them at random for the audit.
Each precinct is then a batch, and all other procedures are the same.
No sorting is needed before the original scan.
The voting system and the ballot image audit both know each sheet's precinct from what is encoded on it.

## Summary

A full ballot image audit, with the images verified, is clearly feasible.
It is a complete auditing solution.
It can be more comprehensive and faster than a hand audit, and still cost effective.
