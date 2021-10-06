# Contribution Guide

Thank you for your interest in helping to grow the site!

*Please note: This guide is very minimal and simply provides annotated examples.
Contributions are welcome.*

For help using Git, see their official documentation: https://guides.github.com/

## Files

All database folders will generally contain the following files:

| File | Description |
| ---- | ---- |
| info.txt | The main file controlling the content of the page. Syntax varies slightly between page types. |
| logo.jpg | An image specified in info.txt to be displayed on the page. Image names may vary depending on its contents. |
| .search.txt | An automatically generated file used by the search engine. This file __should not__ be tampered with. | 



The following sections cover the details of each individual page type.
Notice that every folder is the name of the page created. To edit the content
of the specific page you would edit the info.txt file in that folder.

*It's recommended when creating a new entry to copy an existing folder then adjust the relevant data.*

## Artist

```
.../artist/Secret Stairways/    <- The artist
| - .search.txt
| - info.txt
| - logo.jpg
| - Enchantment of the Ring/    <- One of their releases
    | - releases/
        | - release.txt
        | - 1997N-A/ <- One of the album versions
            | - info.txt
            | - cover.jpg
```

__artist/Secret Stairways/info.txt__
```
[Name]
Secret Stairways                Name 

[Info]
Dungeon Synth                   Genres 
Tolkein, Folklore               Themes
United States                   Country
Baldwinville, Massachusettes    Location. Format: City, State [or its equivalence]
Deceased                        Status. Use: Active, Inactive, Disbanded, or Deceased
1995-1999                       Years Active. Gaps in activity: 1999-2000 2002-2003. If ongoing use: XXXX-Present
None                            Label. None, Self-Released, or a label 
Matthew Davis                   (Optional) Members seperated by a comma

[Notes]                         (Optional)
                                Relevant notes kept clear and concise. 
                                A short bio of an artist is acceptable.
                                Linebreaks are displayed.

[Image]
logo.jpg                        File. (Optional) Display size: logo.jpg -|- XXXpx-XXXpx
                                Max of 400px either direction.

[Albums]                                            Added oldest top, newest bottom. Ensure spelling matches subfolder
Enchantment of the Ring -|- Full-Length -|- 1997    (Name -|- Type -|- Year Released) Type: Full-Length, Split, Demo, EP, or Live ONLY


[Links]
Bandcamp -|- secretstairways.bandcamp.com           (Site name -|- url) Official sites only. Discogs and Metal Archives accepted. 
```

### Conflicts
To resolve naming conflicts, append a number to the folder name [ex. Secret Stairways(2)].
However, remember to still keep the name correct in the info.txt [ie. Secret Stairways]



## Album
__artist/Secret Stairways/Enchantment of the Ring/releases/1997N-A/info.txt__
```
[Name]
Enchantment of the Ring -|- Secret Stairways    (Artist -|- Album)

[Info]
Full-Length                                     Type 
1997                                            Release Date. M D, Y or M, Y or Y. Based upon first release. Digital or physical
Self-Released                                   Label Released. Self-Released or a label
N/A                                             Cat#. N/A if none
Cassette                                        Physical Format
100                                             (Optional) Limitation 

[Cover]
cover.jpg                                       

[Notes]                                         (Optional)
This album was recorded in 1996/1997... 

[Songs]                                         (In order)
{A}                                             (Optional): Adds A to beginning of number to denote side
What Lies Beyond the Door -|- 00:04:41          (Song Title -|- Length)
Reflections on the Lake  -|- 00:03:13
Eve of the Snow Queen -|- 00:02:52
Lammas Tide -|- 00:03:45
{B}                                              So all songs after this would be labeled B-side. (Up to D side supported)
Collecting Primroses -|- 00:02:15
Finvarra's Chessboard -|- 00:02:46
Amongst the Waterlillies -|- 00:02:43
Onward, to Hy Breasail -|- 00:06:41


[Lyrics]                                        (Optional)
({01})                                          Song Number. 
Exanple lyrics                                  Lyrics. Reads linebreaks
({02})
More example lyrics
```
Notice that the albums are subfolders of their artists.

Label information should be based upon first physical release ONLY. If no physical
release is available then digital release information is permissible.

## Label

```
.../label/Out of Season/
| - .search.txt
| - logo.jpg
| - info.txt
```

__label/Out of Season/info.txt__
```
[Name]
Out of Season                                   Name

[Info]
United States                                   Country
PO Box 8597, Portland, ME 04104, USA            Address
Active                                          Status. Active, Inactive, or Closed
Dungeon Synth, Medival Ambient                  Specialties
2008                                            Year Founded
Yes                                             Webstore. Yes or No

[Notes]                                         Links for webstore and email/other contact is required
Out of Season Webstore -|- https://www.outofseasonlabel.com/
info@outofseasonlabel.com -|- mailto:info@outofseasonlabel.com

[Images]
label.webp                                      

[Releases]                                                      Sorted by Cat#
OOS21 -|- Fief -|- I -|- Full-Length -|- 2016 -|- Cassette      (Cat# -|- Artist -|- Album -|- Type -|- Year Released -|- Format)
OOS34 -|- Fief -|- II -|- Full-Length -|- 2016 -|- Cassette
OOS56 -|- Fief -|- III -|- Full-Length -|- 2017 -|- Cassette
OOS75 -|- Fief -|- IV -|- Full-Length -|- 2018 -|- Cassette
OOS110 -|- Fief -|- V -|- Full-Length -|- 2019 -|- Cassette
```

## Split

Splits utilize the same format as albums, except where noted.
```
.../split/In The Kingdom Of Fog/
| - cover.jpg
| - info.txt
```

__split/In the Kingdom of Fog/releases/2021FGR017/info.txt__
```
[Name]
In the Kingdom of Fog -|- Fog Castle \-/ Foglord \-/ Fogweaver      (Album -|- Artists) Alphabetical order seperated by \-/

[Info]
Split                           
November 1st, 2020
Fableglade Records
FGR 017
Cassette
100

[Cover]
cover.jpg

[Songs]
Fog Castle - Dreams of the Mist -|- 00:06:19        (Artist - Song -|- Length)
Fog Castle - Sanctuary of Gemcarvers -|- 00:09:02
Foglord - Light in the Mountain -|- 00:09:04
Foglord - The Essence -|- 00:08:01
Fogweaver - Werelight -|- 00:04:01
Fogweaver - To Call Upon the Fog -|- 00:04:54
Fogweaver - Aihal the Silent -|- 00:04:52
```


## Person
__artist/Tim Rowland/info.txt__
```
PERSON                                  REQUIRED TAG!

[Name]
Tim Rowland

[Info]
United States                           Country from originally.
?                                       Age. ? if unknown. Format: MM/DD/YYYY
Male                                    Gender. Please use Male, Female, Other, or Unknown ONLY

[Notes]                                 (Optional)        

[Images]

[Projects]                              DS related projects. (Project -|- Artist/Label -|- Years -|- Role)
Forklift Operator -|- label -|- 2020-Present -|- All Instruments
Hole Dweller -|- artist -|- 2019-Present -|- All Instruments
Bellkeeper -|- artist -|- 2019-Present -|- All Instruments

[Links]                                If on MA, link to profile 
```

Spelling and capitalization are __EXTREMELY__ important. Please double-check your pages or
they may not function correctly.

## Releases
__artist/Bellkeeper/The First Flame of Lordran/releases/release.txt__
```
2019 -|- Dungeons Deep Records -|- Cassette -|- DDR026                 Date -|- Label -|- Format -|- Cat# [-|- Notes]
2020 -|- Dungeons Deep Records -|- Cassette -|- DDR026 -|- Reissue
```
The release.txt file specifies what is displayed in the versions table of the album. Released are placed in .../releases/(Date)(Cat#) [ie. 2019DDR026, 2020N-A, etc.]. For any release that doesn't have a Cat# please use N-A in both the release.txt and folder name. The first folder alphabetically is the "default" version of that release. This may not match first entry on release.txt. To correct this Date should be specified as YEAR-MONTH-DAY with YEAR being the only requirement. Month and day are yours to use to add specificity to make one release appear ahead of another. If multiple releases occur on one day adding number to the end in the following format is acceptable: Date(2), Date(3), etc. 


## Images

Please only submit after a page has been approved. Images can be added though pull requests. Please keep individual images under 300kb.

ImageMagick can be used to do this easily with `$ mogrify -define jpeg:extent=300kb [image]`