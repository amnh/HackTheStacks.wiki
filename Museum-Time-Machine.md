> #### Create a User Experience that Virtually "Recreates" the Museum at Various Points in History

## Hackathon Findings

**Tango Augmented Reality Tablet.**  This solution 'gamified' collecting floorplans and pages from Hall Guides from specific dates, using these guidebook pages – rather than historic photographic images -- to explore the Museum. The Use of a vertical slider to compare old and new images was fun and highlighted the interest in seeing and exploring with the old floorplan graphics.

**Octopuses' Garden**.  Using Bluetooth beacons, this solution proposed a mobile app that would allow users to see historic hall images (that would be coupled with historic exhibit information) while they explored today's Museum, using a vertical slider to move between old and new images. The use of new images of specimens or spaces that mimic old images of specimens or spaces is a good one. _* This challenge's main image (found online?) depicted the main hall of the Natural History Museum in London (d'oh!). Ouch._

**Polygon Time Machine.** This solution traced floor plan spaces on the floorplan to provide location-based interaction with the map, employing Lat and Long data. Users employ a 'temporal slider' to see the spaces emerge over time, but this was not linked to an images. Potentially, with a link to images and additional work on the map tracing, this could develop into a useful tool.

**_This challenge might have better described the desired outcomes/outputs of the project more explicitly so it stated that the historic images must be presented, along with (and in the same view as) information about date and space, preferably with a floor plan. While provided, the instructions for this challenge didn’t explicitly require use of the AMNH Permanent Halls Master List with Variant Names – and it should have._**

## Hackathon Projects

* [Tango Time Machine](https://github.com/HackTheStacks/TangoTimeMachine) and its [presentation](https://docs.google.com/presentation/d/1p8FYb0Bf-LD3g4QEUbHWZbNIg5068ABSmhNuLE796hc/edit?usp=sharing)
* [Octopus Garden Time Machine](https://github.com/HackTheStacks/OctopusGarden-MuseumTimeMachine) and its [demo](https://slack-files.com/T0F1RNWJE-F352ANEA0-90568e8d70) and [presentation](https://docs.google.com/presentation/d/1bRmrGjIRHY3Wi3xN_tgS8nPozluf6eSMXxfVtpOMsz8/edit?usp=sharing)
* [Polygon Map](https://github.com/HackTheStacks/map) and its [presentation](https://docs.google.com/presentation/d/1Uzc0dj9mUH_LvWRbEHbbAUrSSGk0kKQcZj2ql3nLtsg/edit#slide=id.gc6f80d1ff_0_0)
* [The Room Where It Happens](https://github.com/HackTheStacks/TheRoomWhereItHappens) {not finished, not presented}

## Background

Wouldn't it be cool if we could virtually "recreate" the museum at various points in history? Museum Time Machine would create a user experience that virtually shows people what the museum has looked like and what was exhibited in the past, using images, floor plans, and information from museum publications. The goal is to _**create a user experience that shows people what the museum looked like and what was exhibited in the past.**_ 

![AMNH 1880](https://github.com/amnh/HackTheStacks/blob/master/challenges/Museum_Time_Machine/images/324747_FloorPlan_1880.jpg)

What if visitors to the Library web site could virtually explore images of Museum galleries at different times over the Museum’s history? While our ‘permanent’ exhibits have changed over time, one thing has remained relatively constant: the buildings and galleries on each level. Thousands of Museum images in the Library’s Digital Special Collections site include a tag “Permanent Hall” and the authoritative name of that exhibit. A spreadsheet named “AMNH Permanent Halls Master List with Variant Names” includes all the authoritative Permanent Hall names for all the Museum’s exhibits and the building number/section and floor level. A site plan for the Museum complex “AMNH_siteplan_with_sections_hack_bw.tif” includes all the building/section numbers. 

A collection of historic floor plans (in folder “FloorPlans”) will offer additional inspiration along with the more recent interactive floor plans in the Resources list below.

![](https://github.com/amnh/HackTheStacks/blob/master/challenges/Museum_Time_Machine/images/AMNH_siteplan_with_sections_hack_bw.png)
_**&#42;This plan shows the building or section numbers.**_

Together these resources will provide for the creation of inventive explorations of the Museum’s images by Library researchers and the general public. More images could be added over time to develop a thorough temporal view of the entire Museum. As other resources are digitized and made available, such as the art used to create exhibits or archival documentation of the exhibits’ creation, these too could be added to this interactive exploratory framework allowing for a time machine-like view of the institution’s history. 

An overarching goal is to use images that document how the museum's halls change over time. This includes halls whose content (i.e. exhibit) has changed, or where there is some indication that the image was taken at another time (as indicated by visitor garb or by different arrangement of exhibits). We also want to include all images of halls that no longer exist (for example, Eskimo Hall, Earth History Hall, Oil Geology Hall, etc.) and permanent halls with titles similar to current ones that have since changed location. If permanent halls look identical to today's hall, they should not be included.

>    You may want to review and collaborate with [AMNH API Portal](https://github.com/amnh/HackTheStacks/wiki/AMNH-API-Portal) hackathon teams to discuss 
>    working with API wrappers around DSpace, Omeka, and BHL as documented on the [Online Resources And Data Sets](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets) page.

---

## Solutions

Some possible solutions: 

* _**A mobile app that show people in the museum "What Was There".**_ A museum visitor could move throughout the halls and select images throughout time appropriate to their current location. Possibly also an augmented reality function?

* _**A "Google Maps" style "street view" which has a time dimensional aspect.**_ An experience that lets a user navigate around museum floor plans in space as well as in time! Potentially in virtual reality...?

* _**Whatever else you can think of!**_

---

## Resources

* [Entity records for Permanent Halls](https://github.com/amnh/HackTheStacks/blob/master/challenges/Museum_Time_Machine/data/PH_all_floors.csv)
* [Collected images of floor plans](https://github.com/amnh/HackTheStacks/tree/master/challenges/Museum_Time_Machine/images)
* [Annual Reports](http://lbry-web-003.amnh.org/museum/annual_reports)
* [Natural History Magazine (DSpace)](http://digitallibrary.amnh.org/handle/2246/6144)
* [American Museum Journal (DSpace)](http://digitallibrary.amnh.org/handle/2246/6145)
* [AMNH Permanent Halls Master List with Variant Names](https://github.com/amnh/HackTheStacks/blob/master/challenges/Museum_Time_Machine/data/README.md)
* [Museum General Hall Guides (BHL)](http://www.biodiversitylibrary.org/bibliography/68174#/summary)
* [Digital Special Collections (Omeka)](http://images.library.amnh.org/digital/): Use the "Permanent Hall" field to determine which halls are permanent.
* [Previous floor plans (Internet Archive Wayback Machine)](
https://web.archive.org/web/20110429074932/http://www.amnh.org/exhibitions/permanent/flash.php?framenum=1)
* [Interactive floor plan of current space](http://www.amnh.org/plan-your-visit/interactive-floor-plan)
* [OLD Interactive floor plan of current space](https://web.archive.org/web/20111028071211/http://www.amnh.org/exhibitions/permanent/flash.php?framenum=1)
* [AMNH website](http://www.amnh.org)
* any other publicly available and license free resources you can find (digitized newspapers with images?)
