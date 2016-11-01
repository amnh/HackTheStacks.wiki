> ####Create a User Experience that Virtually "Recreates" the Museum at Various Points in History

##Background

Wouldn't it be cool if we could virtually "recreate" the museum at various points in history? Museum Time Machine would create a user experience that virtually shows people what the museum has looked like and what was exhibited in the past, using images, floor plans, and information from museum publications. The goal is to _**create a user experience that shows people what the museum looked like and what was exhibited in the past.**_ 

![AMNH 1880](https://github.com/amnh/HackTheStacks/blob/master/challenges/Museum_Time_Machine/images/324747_FloorPlan_1880.jpg)

An overarching goal is to use images that document how the museum's halls change over time. This includes halls whose content (i.e. exhibit) has changed, or where there is some indication that the image was taken at another time (as indicated by visitor garb or by different arrangement of exhibits). We also want to include all images of halls that no longer exist (for example, Eskimo Hall, Earth History Hall, Oil Geology Hall, etc.) and permanent halls with titles similar to current ones that have since changed location. If permanent halls look identical to today's hall, they should not be included.

You may want to review and collaborate with [AMNH API Portal](https://github.com/amnh/HackTheStacks/wiki/AMNH-API-Portal) hackathon teams to discuss working with API wrappers around DSpace, Omeka, and BHL as documented on the [Online Resources And Data Sets](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets) page.

>     Prep step: Gather Resources:
>     * External/entrance images: Architectural details building
>     * Date and section at least
>     * Are the halls that no longer exist listed / denoted in Excel or somewhere else?
>     Permanent hall field in Omeka to denote which are perm

---

##Solutions

Some possible solutions: 

* _**A mobile app that show people in the museum "What Was There".**_ A museum visitor could move throughout the halls and select images throughout time appropriate to their current location. Possibly also an augmented reality function?

* _**A "Google Maps" style "street view" which has a time dimensional aspect.**_ An experience that lets a user navigate around museum floor plans in space as well as in time! Potentially in virtual reality...?

* _**Whatever else you can think of!**_

---

##Resources
* [Entity records for Halls](https://github.com/amnh/HackTheStacks/blob/master/challenges/Museum_Time_Machine/data/PermHalls_allFloors_hackathon.xlsx)
* [Collected images of floor plans](https://github.com/amnh/HackTheStacks/tree/master/challenges/Museum_Time_Machine/images)
* [Annual Reports](http://lbry-web-003.amnh.org/museum/annual_reports)
* [Natural History Magazine (DSpace)](http://digitallibrary.amnh.org/handle/2246/6144)
* [American Museum Journal (DSpace)](http://digitallibrary.amnh.org/handle/2246/6145)
* [AMNH Permanent Halls Master List with Variant Names](https://github.com/amnh/HackTheStacks/blob/master/challenges/Museum_Time_Machine/data/README.md)
* [Museum General Hall Guides (BHL)](http://www.biodiversitylibrary.org/bibliography/68174#/summary)
* [Digital Special Collections (Omeka)](http://images.library.amnh.org/digital/): 

>     Marry hall Name/Date to floor plan {NEED TO ADD A LINK TO A DEFINED SUBSET - Dynamic buckets to scrape Omeka by date}

* [Previous Floorplans (Internet Archive Wayback Machine)](
https://web.archive.org/web/20110429074932/http://www.amnh.org/exhibitions/permanent/flash.php?framenum=1)

>     {FILES TO BE ATTACHED}

* [Interactive floor plan of current space](http://www.amnh.org/plan-your-visit/interactive-floor-plan)
* [AMNH website] (http://www.amnh.org)
* any other publicly available and license free resource you can find (digitized newspapers with images?)
