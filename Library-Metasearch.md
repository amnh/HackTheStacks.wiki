> #### Create a Unified Interface to Browse All Internal and External Reference Descriptions

## Hackathon Findings

* Should have stressed the importance of this challenge working alongside [API Portal](https://github.com/amnh/HackTheStacks/wiki/AMNH-API-Portal) challenge
* Structured metadata could have been better illustrated. A diagram of key fields and naming mechanisms could have been useful for hackers to have before the event
* One Big Search conceptually answered the challenge, but further requirements from the library staff will help address the needs of our users

## Hackathon Projects

* [One Big Search](https://github.com/HackTheStacks/one-big-room) and its [prototype](http://amnh-meta-search.herokuapp.com/)
* [metabunz](https://github.com/HackTheStacks/metabunz) and its [presentation](https://docs.google.com/presentation/d/1JM69DM127BnX_miRYRft8m3xI0eqAn7tOkAYUMVmHvY/edit?usp=sharing)
* [AMNH metasearch](https://github.com/HackTheStacks/amnh-meta-search)

## Background

The AMNH library holds an extensive collection of analog publications and archives, most of which can be found in catalogs available online (Sierra). Additionally, the full digitized text of Museum publications are available in the library's digital repository (DSpace). The Digital Special Collections (Omeka) holds thousands of images from digitized photographic negatives, archives, and rare books. To support archive materials and primary resources, the library has been creating unique entity records of museum expeditions and expedition personnel, departments, permanent halls, and temporary exhibitions (xEAC). These entity records provide general descriptions offering context and sometimes links to related resources in the museum.

![database diagram for whitney south sea expedition resources](https://github.com/amnh/HackTheStacks/blob/master/images/databases.png)
_**The library has resources about the Whitney South Sea Expedition in all of our systems. Currently you have to query each database separately to pull this set of information.**_

All of these resources combined provide a rich history of the museum itself through its staff, scientific research and expeditions or exhibitions and special events. To find this material efficiently, a user has to know where to search for a particular asset. For instance, a search for digitized images should be done using the [Digital Special Collections (Omeka) public interface](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#digital-special-collections-omeka). Primary materials (like field books and other expedition related items) are found in our [ArchivesSpace catalog](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#special-collections-archives-archivesspace) of archives and special collections. The [library's online catalog in Sierra](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#library-catalog-sierra) contains the majority of the library’s holdings, but descriptions are limited.

![Henry Fairfield Osborn google search](https://github.com/amnh/HackTheStacks/blob/master/images/henry_fairfield_osborn_Google_Search.png)

_**An example of a Google Instant Answer card with myriad related resources**_

Links to external databases can be entered manually in any one of these systems but it would be great to _**virtually browse all of our descriptions using a single interface.**_ Similar to the example from a Google search pictured above, the library wants to dynamically pull data and generate a visually appealing "instant answer" or info sheet / card that displays relevant images and basic data with links to fuller descriptions. Information can be generated from metadata in the catalogs and from content from digitized publications - maybe it's possible to grab relevant images and text from museum publication PDFs? How should we store search logs, tracking information or analytics about searches? It's up to you, we need you to show us what can be done!

Example search terms to try using: 
* Hyman, Libbie Henrietta, 1888-1969
* Whitney South Sea Expedition of the American Museum of Natural History (1920-1941)
* Akeley, Carl Ethan, 1864-1926
* Hayden Planetarium

All of these separate systems have their own public interfaces for searching and retrieving information and their own REST APIs. While some data may be duplicated in systems (e.g., finding aid data in ArchivesSpace also has a corresponding bibliographic record in Sierra), a user has to choose one of the systems to navigate to find what they are looking for. Many times, a user will repeat the same search on another system's portal page. It is important to describe the material using the most appropriate standards for the format; however, a user has to understand our particular library landscape in order to search the right tool.

Of course any search tool you build and its results pages should have a user-friendly display (mobile-friendly, responsive) and be designed to be visually appealing, as you'll be organizing a lot of information and we want it to be easy to read and navigate. A user should eventually be able to drill down to the specific data source systems in order to see further descriptions (descriptive metadata, basically) on a particular asset, but we'd like you to first design the tool for finding general, not detailed information. We are reserving the "keyword in context" results for the Snippet Search challenge, though you could collaborate with a team and make it a "module" to the library metasearch (see Solutions below).

>    This challenge _**absolutely requires**_ review and collaboration with [AMNH API Portal](https://github.com/amnh/HackTheStacks/wiki/AMNH-API-Portal) 
>    hackathon teams to discuss working with API wrappers around DSpace, Omeka, BHL, and others as documented 
>    on the [Online Resources And Data Sets](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets) page.

---

## Solutions

* _**The basic search interface and results page.**_ We'd like to see what a unified search and results page interface would look like. Show us what you've got!

* _**Faceted searching & search by concept.**_ Create an interface with dynamically generated results that allow users to search by concept / category such as: Person, Expedition, Exhibition, Halls, Temp Hall, Departments. This can use the [controlled list of names](https://docs.google.com/spreadsheets/d/1uk8RjsOo1F9ErQEn_F-4ymHhCVFPgRWEg_65jHbMry8/edit?usp=sharing) and other resources listed in the [AMNH API Portal Challenge](https://github.com/amnh/HackTheStacks/wiki/AMNH-API-Portal).

* _**"You May Also Be Interested In..."**_ See if you can come up with a way to generate related search queries - maybe this can be built through capturing search histories or maybe by inferring relationships based on content of materials being sourced? Maybe there's a way to refine within a search - can the search strings be saved to develop some learned behavior? People who searched "X" also searched "Y"? We'd love to see what you come up with for this.

* _**Incorporate the "snippet" mode of viewing information into your search results.**_ Display snippets of search result information with links to expand and display a larger view of additional content, or otherwise link to external documentation. This would involve collaborating with teams who are working on the [Snippet Search](https://github.com/amnh/HackTheStacks/wiki/Snippet-Search) challenge.

* _**Is there something we missed?**_ What else can you think of? What would make a "metasearch" more useful or powerful?

---

## Resources

* [Online Resources And Data Sets](https://github.com/amnh/HacktheStacks/wiki/Online-Resources-And-Data-Sets): Contains all relevant information for this challenge!
* [AMNH API Portal Challenge](https://github.com/amnh/HackTheStacks/wiki/AMNH-API-Portal)
* [Snippet Search Challenge](https://github.com/amnh/HackTheStacks/wiki/Snippet-Search)
