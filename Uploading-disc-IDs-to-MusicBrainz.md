# This is a quick guide on uploading a disk ID to MusicBrainz
LyricRipper relies on MusicBrainz in order to identify the audio CD. If MusicBrainz can't identify the disk, the rest of this script won't be able to function. 

Start by creating an account on MusicBrainz:

https://musicbrainz.org/register?returnto=%2F

Download "Picard" by MusicBrainz to your computer:

https://picard.musicbrainz.org/

Once installed, launch Picard and put your audio CD in the CD-ROM. Click the button in the toolbar  to "Lookup CD". If your disk ID can't be found in their database, you'll receive the message that "No Matching releases found for this disk". Click on "Submit Disk ID"

![image](https://github.com/t1b3r1um/LyricRipper/assets/55851568/28b39a84-eea5-4cee-b326-78494a61b32b)

This will launch the default web browser and allow you to search for the artist / release. In the "Artist" field, enter the name of the artist, and click "search". This will return a list of artists. Tick the box next to the actual artist (if available) and click "select". If the artist is NOT on the list, you will need to manually create it.
 
![image](https://github.com/t1b3r1um/LyricRipper/assets/55851568/482294ea-f098-49d8-a5ce-363a82f3f404)

Next, you should see a list of albums. You will need to select the correct album AND album type. In the screenshot below for example, "Sylar" has two albums, both with different formats and different regions. For our example, we have the album "Seasons" in the US release:

![image](https://github.com/t1b3r1um/LyricRipper/assets/55851568/3e5bbcfc-9520-42da-ac46-443ac42722ae)

If the album isn't listed, select the option to "Add a new release". If you see your album, but the only available format is "Digital Media", you will need to add the release (format). I'd suggest copying the digital media's data when creating a new release.

If the album is available in the format/region, select the option to "Attach CD TOC"

Next, MusicBrainz will ask you to confirm the entry and allow you to enter a note regarding your submission. Personally, the majority of my CDs are second hand, and don't know where they were originally purchased from. I always put in the full bar code on the back of the CD case in the notes section. If you purchase your audio CDs from a reputable place (no, eBay isn't reputable) then you can also include the ad listing.

![image](https://github.com/t1b3r1um/LyricRipper/assets/55851568/ff5e8b1f-0951-4fb7-a838-c0c01ce478c0)

Click "Enter edit"

Your disk ID has now been added to MusicBrainz:

![image](https://github.com/t1b3r1um/LyricRipper/assets/55851568/979419de-d193-413f-895d-e05aa71ddcea)


If you switch back to Picard and re-run the "CD Lookup", it will return the album you just entered:

![image](https://github.com/t1b3r1um/LyricRipper/assets/55851568/aab4f720-7dfd-4c54-95b1-2cb0a1d27091)


At this point, LyricRipper should be able to rip and import your CD! 

## Disclaimer
This is not meant to be a complete guide covering all situations you encounter. I created this in order to hopefully help walk you though the basic operation of MusicBrainz as it wasn't _completely_ straight forward the first time I ran through the process. 