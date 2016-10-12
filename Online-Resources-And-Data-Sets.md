###AMNH Library Systems

These systems are the central focus of the [AMNH API Portal challenge](https://github.com/amnh/HackTheStacks/wiki/AMNH-API-Portal) and relate to many of the other challenges - see each [challenge](https://github.com/amnh/HackTheStacks/wiki/Challenges) for details. Teams working on challenges related to these systems should collaborate with teams working on the AMNH API Portal!

**Library catalog (Sierra):** [http://www.amnh.org/our-research/research-library/library-catalog/] (http://www.amnh.org/our-research/research-library/library-catalog/)

Descriptions of holdings in the library including books, serials, archives and special collections. Also includes books from Ornithology, Osborne Library and Herpetology. Some records have links to DSpace and Biodiversity Heritage Library ("Click here for online version/availability"). Example: [American Museum novitates] (http://libcat1.amnh.org/search?/Xnovitates&SORT=DZ/Xnovitates&SORT=DZ&extended=1&SUBKEY=novitates/1%2C3957%2C3957%2CE/frameset&FF=Xnovitates&SORT=DZ&10%2C10%2C). Best place to begin a search as it crosses formats and location. Downside: for collections-based material, the descriptions may be too general and relevant content may not come up in a search. 

**Digital Special Collections (Omeka):** [http://images.library.amnh.org/digital/] (http://images.library.amnh.org/digital/)

Digitized images from the library's vast photo negative and slide collection. Also includes Rare Books and some archives materials. Pull for image-based results and metadata (location, content and identities may be included).

**Digital Library (DSpace):** [http://digitallibrary.amnh.org/handle/2246/6049] (http://digitallibrary.amnh.org/handle/2246/6049)

The Library's digital repository for AMNH publications such as scientific publications, Annual Reports, and others. Also includes some research data sets, manuscripts and dissertations from the Richard Gilder Graduate School. There is duplication of metadata from the Library's catalog. Possible use of keyword search of OCR text for relevant hits. This could borrow from Snippet Search to highlight the best matches. Publication covers may be used as graphic representations. Images may be searched based on their captions.

**Special Collections Archives (ArchivesSpace):** [http://data.library.amnh.org:8081/] (http://data.library.amnh.org:8081/)

Descriptions of archives on collection and container levels which are specific to series or folders within a collection. An abbreviated collection description is also available in the Library catalog. ArchivesSpace goes deeper in describing the materials found _in a collection_. Can be used to pull relevant data from folder-level descriptions, offering better potential for discovery.

**AMNH Library Authorities (xEAC):** [http://data.library.amnh.org:8082/orbeon/xeac/] (http://data.library.amnh.org:8082/orbeon/xeac/)

A database of museum related entities: people, departments (some), permanent halls, expeditions. Provides general information about the entities, some more detailed than others. Includes links to related entities and related materials providing a very rich resource for entity networks, or identity constellations. See the [Whitney South Sea Expedition] (http://data.library.amnh.org:8082/orbeon/xeac/id/amnhc_2000164#relations). The names and resources have all been hard-coded into the record, but we anticipate a future where the relationships may be pulled together dynamically. Very useful to note: controlled and local versions of the names are identified, geographic locations are listed separately and linked to external databases, includes structured data such as timelines, associated dates and roles. There is huge potential for visualization using this metadata. Unlike the above resources, xEAC provides information the who, what, when, where and why of content creators. All identities in the database have unique IDs.

**SNAC, International cooperative for entities:** [http://socialarchive.iath.virginia.edu/snac/search] (http://socialarchive.iath.virginia.edu/snac/search)

SNAC is also a database for entities. It has been called the "Facebook for dead people" because of the relational networks. The current beta prototype includes hundreds of thousands of records, mostly derived from catalog and finding aid (archives) descriptions. This may not be helpful in this challenge, but we are planning to contribute many of our records to the database. Below is a [rough visualization] (http://socialarchive.iath.virginia.edu/ark:/99166/w6wx3qrw?mode=RGraph) of their [Whitney South Sea Expedition] (http://socialarchive.iath.virginia.edu/ark:/99166/w6wx3qrw) identity constellation.

![Whitney South Sea Expedition identity constellation by SNAC](https://github.com/amnh/HackTheStacks/blob/master/images/snac_whitneyVisual.png)

**Biodiversity Heritage Library (external partner):** [http://www.biodiversitylibrary.org] (http://www.biodiversitylibrary.org)

AMNH is a participating member of this consortium of natural history and botanical libraries. We contribute digitized publications and field work to be accessed openly in a global “biodiversity commons.” There is some overlap between DSpace and BHL. Like DSpace, this is useful for searching content within a resource and pulling graphic elements or images for the results page.

**Wordpress, blog platform for special projects:** [http://images.library.amnh.org/hiddencollections/] (http://images.library.amnh.org/hiddencollections/)

An outreach tool used to highlight archival material housed in our collections and describe our grant project goals. Posts feature unique artifacts and general backgrounds written by student interns. We published lists of entities in spreadsheets and other useful resources as a way of documenting our process of building out our descriptive metadata. This site can be mined for images relating to search queries. Not all images are captioned, but the content is described in the blog posts.


* [AMNH DSpace Digital Repository](http://digitallibrary.amnh.org/)
* [DSpace Open Archives Initiative Harvesting](http://digitallibrary.amnh.org/oai/request?verb=Identify)
* [SWORD](https://www.digitallibrary.amnh.org/sword/)
* [Sierra – Library OPAC*](http://www.amnh.org/our-research/research-library/library-catalog) - Sierra REST API documentation. Models, schema, and parameters: https://sandbox.iii.com/docs/Content/zReference/operations.htm. REST resource objects: https://sandbox.iii.com/docs/Content/zReference/resources.htm. Sierra developer portal: https://developer.iii.com. *Need to generate API keys*

* [xEAC](http://data.library.amnh.org:8082/orbeon/xeac/)
*Documentation for API?*
Dependency: email Ethan Gruber regarding API - does EXIST have an API

* [ArchivesSpace](http://lbry-web-006.amnh.org:8080/][http://lbry-web-006.amnh.org:8080/)
Documentation on [ArchivesSpace API](http://archivesspace.github.io/archivesspace/api/)

* [AMNH Digital Special Collections – Omeka site](http://images.library.amnh.org/digital/)
Administrator may issue API key and manage permissions for keys issued. [Documentation on the Omeka API](https://omeka.org/codex/Managing_API_Settings)

* [Hidden Collections – WordPress site Version 4.6.1](https://images.library.amnh.org/hiddencollections/)
[WP REST API - plugin](https://wordpress.org/plugins/json-rest-api/)

###Computer Vision / Text Reading Implementations

* https://bitbucket.org/petermr/imageanalysis: Basic routines for processing scientific and similar diagrams. Primarily works on clear primitives shapes (lines, symbols, curves, polygons, clear text).

* https://bitbucket.org/petermr/diagramanalyzer: Takes a set of graphics primitives from ImageAnalysis (mixture of paths and pixels) originating from diagrams and turns them into an approximation of the original diagram.

* https://github.com/HackTheDinos/saplingdetector: Derives phylogenetic tree data from images; text reading, pathfinding

* [PLOS ONE Phylogeny Corpus](https://www.flickr.com/photos/123621741@N08/) (Testing data for image analysis)

* [Google Vision API](https://cloud.google.com/vision/)

* [Facebook DeepMask and SharpMask](https://github.com/facebookresearch/deepmask)

* [ClarifAI](https://www.clarifai.com/)
