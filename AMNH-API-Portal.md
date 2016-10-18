> ####A Unified Online Gateway for AMNH APIs

##Background

Since its inception, the AMNH Research library has been generating significant amounts of data pertaining to the Museum's historic halls, exhibitions, expeditions, scientific departments, publications, rare materials and ephemera. In recent years, the Research Library has focused on digitizing its collections and making much of the digital content available online using open source applications and open data standards.

Making the Research Library’s digital content available in machine-readable data and accessible via an API not only enables data sharing within AMNH, but allows for other institutions to leverage our digital assets to enrich their own collections and make valuable connections to related content. The challenge here is to make an easy to use, accessible API or series of APIs that enables access to specific types of resources across all library systems.

Create a repository for any API's created during the Hackathon and for pre-existing Research Library APIs.  

This repository will be a prototype for a Museum-wide API portal for any Museum department to park APIs, along with relevant documentation. 

The resulting code for the API Portal may be shared with the wider world in hopes that similar institutions can may adopt a similar solution for opening their data. This tool will broaden the access of our data and diversify the ways in which people may interact with it. We see this API portal being used by the public, librarians, archivists, researchers, developers, educational institutions, and AMNH staff. Additionally, similar institutions may adopt our code base for the API portal or for combining resources into a single API. 


The library systems below are extensively explained and documented on the [Online Resources And Data Sets](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets) page and must be used for this challenge:

* [Omeka](http://images.library.amnh.org/digital/)
* [DSpace](http://digitallibrary.amnh.org/)
* [WordPress](https://images.library.amnh.org/hiddencollections/)
* [Sierra](http://libcat1.amnh.org/)
* [xEAC](http://data.library.amnh.org:8082/orbeon/xeac/)
* [ArchivesSpace](http://lbry-web-006.amnh.org:8080/)

##Solutions

We are relying upon your experience in developing APIs to help us determine the best way to organize access to this collection of systems. 

Site Components
1.	Instructions for use
2.	Use case
3.	API key generator
4.	Authentication 

Visual 
1.	Table of contents page components
2.	User-friendly display
3.	Designed to be visually appealing, organizing the information so that it is easy to read and navigate

Infrastructure
1.	Strategy for implementing a Library API in a sustainable way
2.	Monitoring/limiting types of queries
3.	Server/database considerations

Privacy
1.	Permission based levels of access – public vs. museum staff vs. library staff

Below are a number of example sites from other institutions who have created API portals:
* [NYPL's Digital Collections API](http://api.repo.nypl.org/)
* [Serials Solutions API: [[http://api.summon.serialssolutions.com/][http://api.summon.serialssolutions.com/]]
* [DPLA API: [[https://dp.la/info/developers/codex/][https://dp.la/info/developers/codex/]]
* [NASA API](https://api.nasa.gov/#getting-started)
* [Biodiversity Heritage Library API](https://biodivlib.wikispaces.com/Developer+Tools+and+API)


# Sharing Vocabs

Consistency is the key to creating useful metadata. Applying controlled terms to resources will allow for better discovery potential. 

We need a centralized tool for controlled vocabularies used in the museum: to share locally controlled names and pull controlled names from trusted sources such as the Library of Congress. This app will allow the Library to share and update terms with other departments in the museum. Synonyms of variant or alternative terms should also be searchable but directed to the controlled term.

### **Types of Ontologies**
* Persons
* Corporations
* Subject headings
* Format
* Titles (variant titles)
* Geographical location
* Roles
* Location of material (local)

### **Sources**
[Library of Congress] (http://id.loc.gov/)
* persons, corporations, subject headings, format, titles, geographic locations, roles

[Getty, Thesaurus of Geographic Names] (http://www.getty.edu/research/tools/vocabularies/tgn/)
* geographic locations

Local lists
* persons, corporations, location of material, and anything else that does not have an authority

### **We need this tool to**
* Add/Delete terms
* Update lists automatically
* Identify dupes in order to establish one controlled term for each name
* Assign synonyms
* Plugin to existing databases for auto-suggestions from our pool of terms

##Resources