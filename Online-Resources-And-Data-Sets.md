#AMNH Library Systems

These systems are the central focus of the [AMNH API Portal challenge](https://github.com/amnh/HackTheStacks/wiki/AMNH-API-Portal) and are key resources for many of the challenges - see each [challenge](https://github.com/amnh/HackTheStacks/wiki/Challenges) for details. Teams working on challenges that use these systems should collaborate with teams working on the AMNH API Portal and determine what calls / API wrappers they need!

You may require various API keys to work with these systems; contact Jen Cwiok on the Slack for more details!

---

###[Library catalog (Sierra)](http://www.amnh.org/our-research/research-library/library-catalog/)

Sierra is the online catalog for all analog library media. It contains *descriptions of books, serials, archives, art, videos, and special collections*. Some records have links to [[DSpace|https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#digital-library-dspace]] (the digital library) and [[Biodiversity Heritage Library|https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#biodiversity-heritage-library-bhl]]. It's the best place to begin a search as it crosses formats and location. Downside: for collections-based material, the descriptions may be too general and relevant content may not come up in a search.

**Sierra example:** [American Museum novitates](http://libcat1.amnh.org/search?/Xnovitates&SORT=DZ/Xnovitates&SORT=DZ&extended=1&SUBKEY=novitates/1%2C3957%2C3957%2CE/frameset&FF=Xnovitates&SORT=DZ&10%2C10%2C).
 
  * [**Sierra REST API documentation: Models, schema, and parameters**](https://sandbox.iii.com/docs/Content/zReference/operations.htm)
  * [**Sierra REST API documentation: REST resource objects**](https://sandbox.iii.com/docs/Content/zReference/resources.htm)
  * [AMNH Sierra API] (https://libcat1.amnh.org/iii/sierra-api/swagger/index.html)
  * [Sierra developer portal](https://developer.iii.com)

--- 

###[Digital Special Collections (Omeka)](http://lbry-web-007.amnh.org/digital/)

Omeka contains *digitized images* and *catalog numbers* from the library's vast photo negative and slide collection, primarily used in web publishing. It also includes *Rare Books and some archives materials*. Pull for image-based results and metadata (location, content, and identities may be included).

* [**Omeka REST API Documentation**](http://omeka.readthedocs.io/en/latest/Reference/api/)
* [Enabling the Omeka API](https://omeka.org/codex/Managing_API_Settings)

--- 

###[Digital Library (DSpace)](http://digitallibrary.amnh.org/handle/2246/6049)

DSpace is a digital repository for *AMNH publications such as scientific publications, Annual Reports, and other documents*. It also includes some *research data sets, manuscripts and dissertations* from the Richard Gilder Graduate School. There is duplication of metadata from [[Sierra|https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#library-catalog-sierra]], the Library's catalog. It can possibly be used for keyword search of OCR text for relevant hits. This could borrow from the results display made for [Snippet Search](https://github.com/amnh/HackTheStacks/wiki/Snippet-Search) to highlight the best matches. Publication covers may be used as graphic representations. Images may be searched based on their captions.

* [AMNH DSpace Digital Repository](http://digitallibrary.amnh.org/)
* [**DSpace REST API Documentation**](https://wiki.duraspace.org/display/DSDOC5x/REST+API)
* [AMNH DSpace Digital Repository REST API] (https://digitallibrary.amnh.org/rest)
* [**AMNH DSpace OAI Documentation**] (https://wiki.duraspace.org/display/DSDOC5x/OAI)
* [DSpace Open Archives Initiative Harvesting](http://digitallibrary.amnh.org/oai/request?verb=Identify)

---

###[Special Collections Archives (ArchivesSpace)](http://data.library.amnh.org:8081/)

Descriptions of archives on collection and container levels which are specific to series or folders within a collection. An abbreviated collection description is also available in the Library catalog. ArchivesSpace goes deeper in describing the materials found _in a collection_. Can be used to pull relevant data from folder-level descriptions, offering better potential for discovery.

* [**ArchivesSpace REST API Documentation**](http://archivesspace.github.io/archivesspace/api/)
* [ArchivesSpace GitHub](https://github.com/archivesspace/archivesspace?src=sidebar)

---

###[Hidden Collections (Wordpress, blog platform for special projects)](http://images.library.amnh.org/hiddencollections/)

An outreach tool used to highlight archival material housed in our collections and describe our grant project goals. Posts feature unique artifacts and general backgrounds written by student interns. We published *lists of entities in spreadsheets and other useful resources* as a way of documenting our process of building out our descriptive metadata. This site can be mined for *images relating to search queries*. Not all images are captioned, but the content is described in the blog posts.

* [**WP REST API - plugin**](https://wordpress.org/plugins/json-rest-api/)
* [Museum Personal Names](http://images.library.amnh.org/hiddencollections/wp-content/uploads/2011/12/MASTER_amnhPersons_20140618.pdf) (example)

---

###[AMNH Library Authorities (xEAC)](http://data.library.amnh.org:8082/orbeon/xeac/results/)

 	
EAC-CPF - Encoded Archival Context for Corporate Bodies, Persons, and Families - is an XML-Schema. It provides a grammar for encoding names of creators of archival materials and related information. xEAC is an open-source XForms-based application for creating and managing EAC-CPF collections. The AMNH implmentation is a database of museum related entities: people, departments (some), permanent halls, expeditions. it provides general information about the entities, some entries more detailed than others. It includes links to related entities and related materials providing a very rich resource for entity networks, or identity constellations.

See the [Whitney South Sea Expedition](http://data.library.amnh.org:8082/orbeon/xeac/id/amnhc_2000164#relations). The names and resources have all been hard-coded into the record, but we anticipate a future where the relationships may be pulled together dynamically. Very useful to note: controlled and local versions of the names are identified, geographic locations are listed separately and linked to external databases, includes structured data such as timelines, associated dates and roles. There is huge potential for visualization using this metadata. Unlike the above resources, xEAC provides information the who, what, when, where and why of content creators. All identities in the database have unique IDs.

* [**eXist REST API Documentation**](http://exist-db.org/exist/apps/doc/devguide_rest.xml)
* [AMNH eXist REST API] (http://data.library.amnh.org:8082/exist/rest/)
* [xEAC on GitHub](https://github.com/ewg118/xEAC)
* [EAC-CPF XML schema home page](http://eac.staatsbibliothek-berlin.de/)
* [AMNH xEAC](http://data.library.amnh.org:8082/orbeon/xeac/)

---

###[SNAC, International cooperative for entities](http://socialarchive.iath.virginia.edu/snac/search)

SNAC is also a database for entities using EAC-CPF. It has been called the "Facebook for dead people" because of the relational networks. The current beta prototype includes hundreds of thousands of records, mostly derived from catalog and finding aid (archives) descriptions. Because there is no automated way to pull records, this site may not be helpful in particular challenges, but we are planning to contribute many of our records to their database. Below is a [rough visualization](http://socialarchive.iath.virginia.edu/ark:/99166/w6wx3qrw?mode=RGraph) of their [Whitney South Sea Expedition](http://socialarchive.iath.virginia.edu/ark:/99166/w6wx3qrw) identity constellation.

![Whitney South Sea Expedition identity constellation by SNAC](https://github.com/amnh/HackTheStacks/blob/master/images/snac_whitneyVisual.png)

---

###[Biodiversity Heritage Library (BHL)](http://www.biodiversitylibrary.org)

AMNH is a participating member of the BHL consortium of natural history and botanical libraries. We contribute *digitized publications and field work* to be accessed openly in a global "biodiversity commons." There is some overlap between [[DSpace|https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#digital-library-dspace]] and BHL. Like DSpace, this is useful for searching content within a resource and pulling graphic elements or images for the results page.

* [**BHL REST API Documentation**](http://www.biodiversitylibrary.org/api2/docs/docs.html)
* [BHL developer page](https://biodivlib.wikispaces.com/Developer+Tools+and+API)

---

#Computer Vision / Text Reading Implementations

* https://bitbucket.org/petermr/imageanalysis: Basic routines for processing scientific and similar diagrams. Primarily works on clear primitives shapes (lines, symbols, curves, polygons, clear text).

* https://bitbucket.org/petermr/diagramanalyzer: Takes a set of graphics primitives from ImageAnalysis (mixture of paths and pixels) originating from diagrams and turns them into an approximation of the original diagram.

* https://github.com/HackTheDinos/saplingdetector: Derives phylogenetic tree data from images; text reading, pathfinding

* [PLOS ONE Phylogeny Corpus](https://www.flickr.com/photos/123621741@N08/) (Testing data for image analysis)

* [Google Vision API](https://cloud.google.com/vision/)

* [Facebook DeepMask and SharpMask](https://github.com/facebookresearch/deepmask)

* [ClarifAI](https://www.clarifai.com/)

---

#Miscellaneous Resources and Other External Systems

* [Library of Congress](http://id.loc.gov/): persons, corporations, subject headings, format, titles, geographic locations, roles

* [Getty, Thesaurus of Geographic Names](http://www.getty.edu/research/tools/vocabularies/tgn/): geographic locations

* [AMNH local lists: persons, corporations, location of material, and anything else that does not have an authority](https://docs.google.com/spreadsheets/d/1uk8RjsOo1F9ErQEn_F-4ymHhCVFPgRWEg_65jHbMry8/edit?usp=sharing)
