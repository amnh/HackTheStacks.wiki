> #### Build an ArchivesSpace Integrated Tool to Track/Manage Fieldnotes & Expedition Media

## Hackathon Findings

Three creative projects proved that the general concept is doable. In future Hackathons, work closely with teams to define the scope of the problem and the needs of the client more clearly. Since the event, we determined that this project is worth pursuing in greater depth, possibly as a pre-accessioning tool to capture metadata for future (EAC) harvesting--will apply for grant funding (NEH). Must conduct a user needs and interface analysis. 

## Hackathon Projects

* [Lucinda](https://github.com/HackTheStacks/lucinda) and its [presentation](https://docs.google.com/presentation/d/1BoCTG8vudWISQQ4EAejh4000eQWnjRFzcJuq1vbojXU/edit?usp=sharing)
* [Octopus Garden Expedition Tracker](https://github.com/HackTheStacks/OctopusGardenExpeditionTracker) and its [presentation](https://docs.google.com/presentation/d/1Kv8VEGyLmh6EBOW6KcBQepQgqnCfzrm8pc3T9offToI/edit#slide=id.p)
* [Fun Expeditions](https://github.com/HackTheStacks/fun-expeditions) and its [demo](https://www.youtube.com/watch?v=UmVUMh7fBQs)

## Background

Field expeditions are a major part of the Museum’s scientific mission, with researchers, students, and curators participating in dozens of expeditions annually. From studying primates in Vietnam to surveying crocodiles in Cuba, fieldwork adds to the Museum's preeminent collections and informs its exhibitions and educational efforts.

![All the AMNH expeditions that took place in 2015](https://github.com/amnh/HackTheStacks/blob/master/images/expeditions.png)
_**All the AMNH expeditions that took place in 2015**_

The qualitative, observational data recorded by scientists during field expeditions are compiled into fieldnotes, or field books. Fieldnotes observe primary source specimens, or collections of specimens, that straddle research disciplines. They span the history of the museum in every science department and are still being created today. Fieldnotes are compiled in a wide variety of formats, sometimes as books or papers, but increasingly as "born-digital" objects. They may exist individually or as collections. It is also possible to encounter a set of fieldnotes that has been disassociated materially and rehoused within several different archival collections.

These records have intrinsic archival value, but they are often deposited by the creator after an expedition without capturing any information about them or registering their existence. Since fieldnote data is always needed and never obsolete, the scientists who create it often keep it close at hand, initially. Over time, and as departments evolve, fieldnotes may find their way into department field book repositories, or they may be transferred to the library as individual objects or as part of an archival collection. Fieldnotes that remain in the science departments are outside the Library's purview. We may not know of their existence unless they have been transferred physically to the Library. Additionally, since the Library has not traditionally tracked fieldnotes, these resources may be integrated into current archival collections, but not defined as such.  

**We need a way to track fieldnotes in the museum as they are created/identified, including if they have been cataloged, scanned, or made available online. This tool would track/manage the life-cycle of fieldnote data, which would allow staff the means to provide access and control over museum resources.**

The goal is to create a tool that would allow museum and scientific staff to easily track fieldnote items (expedition media), no matter the format/volume or where they're held or how they're shared over time, including their extent, their location, their ownership, or if they have been physically transferred to or accessioned by the Library. We want to answer questions, such as:

* What is this? 
* What expedition did this come from? 
* When and where was this created? 
* Who created this? Is this person an AMNH staff person? 
* Where is this located? Is it in a department? The library? Is this off-site?
* Who last took this and is responsible for this now? 
* Is this in the Library catalog? Any catalog?
* Is this born-digital? Has this been digitized? 

This tool would allow for tracking actions on objects our traditional databases/tools were not meant to do. Ideally, it will be user-friendly and comfortable for non-archivists/librarians to use, yet integrate into more complex systems for data management by collection managers and library staff.

One such system, which is open source and becoming a standard for archival collections, is the product called [ArchivesSpace](https://github.com/amnh/HacktheStacks/wiki/Online-Resources-And-Data-Sets#special-collections-archives-archivesspace). We would like to explore the option of using ArchivesSpace for tracking expedition media, but it is still under development and would require customization to get us exactly what's required. In the meantime, we'd like to create a prototype that will give us the first iteration of this fieldnote tracker and try to connect it with our systems.

---

### Stories:

#### As a Creator
I would like to have a place to record basic information about the field documentation I have generated on expedition and note where it exists today.

#### As an Archivist
I would like a place to record expedition and related documentation metadata that will feed into the two systems that we use: ArchivesSpace for physical material descriptions and xEAC for the intellectual description of Creator and Expedition. 

#### As an Archivist 
I would like a place to be able to track what work has been done on the materials, if the materials have been digitized, and where they can be found. 

#### As a User 
I would like to report on items with Expedition Tracker tag in any ArchivesSpace repository and to be able to download the results.

--- 

### Fields Needed:
* Please use DACS data standard (in Resources below)

#### **Expedition/What**
* Autocomplete from xEAC if already existing
* Offer "did you mean this ___" suggestions based on xEAC data, if possible
* Data field: Agent > Corporate Entity

#### **Dates/When**
* [1923 or 1923-1933]
* Data field: Resource > Dates (can expand to 'Begin' and 'End')

#### **Creator/Who**
* Autocomplete from xEAC if already existing
* Offer "did you mean this ___" suggestions based on xEAC data, if possible
* Data field: Agent > Person

#### **Local/Where**
* Use Getty, Thesaurus of Geographic Names 
* Data field: Subjects

#### **Notes/Why**
* Free text would like to suggest recording funder, expedition goals, additional participants
* Data field: Resource > Notes > General

#### **Name of Item**
* Title of object or collection
* Data field: Resource > Title

#### **Description of Media**
* May need to provide a pick list
* Data field: Resource > Notes > Physical Description
* **Born-digital/Digitized? If so, where?**
* Data field: Resource > Notes > Physical Characteristics and Technical Requirements

#### **Current Location/Status of Item**
* Provenance
* Data field: Resource > Notes > General
* State if part of a larger collection
* Data field: Resource > Notes > Related Material


### **Save**
Save should write to ArchivesSpace "Expedition Tracker" repository and generate a XML file for xEAC if there are new records being created for expeditions or creators of field notes.

---

## Solutions

Consider creating solutions in the languages / platforms that ArchivesSpace is built in to be able to cleanly contribute back to their open source project.

* _**Integrate the AMNH xEAC into ArchivesSpace.**_ Look at the Agents and Locations REST objects in ArchivesSpace and determine how the AMNH xEAC can be incorporated into it.

* _**Create the check-in interface for current and new field books.**_ Using the stories described above, and the fields available in DACS and ArchivesSpace, help us create an easy to use "check-in" app where the creators of fieldnotes can register their materials with us.

---

## Resources

* [ArchivesSpace](https://github.com/amnh/HacktheStacks/wiki/Online-Resources-And-Data-Sets#special-collections-archives-archivesspace)
* [AMNH xEAC](https://github.com/amnh/HacktheStacks/wiki/Online-Resources-And-Data-Sets#amnh-library-authorities-xeac)
* [Library catalog (Sierra)](https://github.com/amnh/HacktheStacks/wiki/Online-Resources-And-Data-Sets#library-catalog-sierra)
* [Getty, Thesaurus of Geographic Names](http://www.getty.edu/research/tools/vocabularies/tgn/): geographic locations
* [AMNH local lists: persons, corporations, location of material, and anything else that does not have an authority](https://docs.google.com/spreadsheets/d/1uk8RjsOo1F9ErQEn_F-4ymHhCVFPgRWEg_65jHbMry8/edit?usp=sharing)
* [DACS Data Standard] (http://www2.archivists.org/groups/technical-subcommittee-on-describing-archives-a-content-standard-dacs/dacs)
* [2015 Annual Report on CartoDB](https://sineadamnh.carto.com/tables/table_2015_expeditions/public)