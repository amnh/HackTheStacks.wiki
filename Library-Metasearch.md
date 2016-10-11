AKA Dynamic Reference Search Tool
### **Background**
The AMNH library holds an extensive collection of publications and archives. Most of the resources can be found in catalogs available online. Additionally, the Museum’s publications are available in full text in the library’s digital repository. The Digital Special Collections holds thousands of images from digitized photographic negatives, archives and rare books. To support archive materials and primary resources, the library has been creating entity records of museum expeditions and expedition personnel, departments, permanent halls, and temporary exhibitions. These entity records provide general descriptions offering context and sometimes links to related resources in the museum.
 
All of these resources combined provide a rich history of the museum itself through its staff, scientific research and expeditions or exhibitions and special events. To find this material efficiently, a user has to know where to search for a particular asset. For instance, a search for digitized images should be done using the [Omeka public interface](http://images.library.amnh.org/digital/). Primary materials are found in our [ArchivesSpace catalog](http://data.library.amnh.org:8081/) of archives and special collections. The [library's online catalog](http://www.amnh.org/our-research/research-library/library-catalog/) contains the majority of the library’s holdings, but descriptions are limited.
### **Challenge**
Links to external databases can be entered manually in any one system but it would be great to VIRTUALLY BROWSE ALL OF OUR DESCRIPTIONS USING A SINGLE INTERFACE.

Similar to the example from a Google search pictured below, the library wants to dynamically pull data into a visually appealing info sheet displaying relevant images and basic data with links to fuller descriptions. In other words, we want something that can generate a page “on the fly”.

![Henry Fairfield Osborn google search]( https://github.com/amnh/HackTheStacks/blob/master/images/henry%20fairfield%20osborn%20%20%20Google%20Search.png)

All of these separate systems have their own public interface for searching and retrieving information. While some data may be duplicated in systems (e.g., finding aid data in ArchivesSpace also has a corresponding bibliographic record in Sierra), a user has to choose a system to navigate to find what they are looking for. Many times, a user will repeat the same search in another portal. It is important to describe the material using the most appropriate standards for the format; however, a user has to understand our particular library landscape in order to search the right tool.

### **Wish List**
DYNAMIC
* We don’t want yet another system to manage, but we do want this tool to access the live versions of existing databases
* Generate related search queries, can be built upon search histories or inferred relationship based on content of materials being sourced; like a “You may also like” category?
* Way to refine within a search; can the search strings be saved to develop some learned behavior? People who searched “X” also searched “Y”? 

VISUAL
* Display snippets of information with a link to expand, or link to external documentation.
* User-friendly display (mobile-friendly?)
* Designed to be visually appealing, organizing a lot of information that is easy to read and navigate

FACETED SEARCHING & SEARCH BY CONCEPT
* An interface with dynamically generated results that are based on concepts such as: Person, Expedition, Exhibition, Halls, Temp Hall, Departments
* Have categories listed for faceted searching. [Example] (http://apps.webofknowledge.com/Search.do?product=ZOOREC&SID=4CxUd16h9NMBI74ytYx&search_mode=GeneralSearch&prID=12c1a00e-2b69-40ee-a7b4-da755691ea4c)
* This can use [controlled list of names](https://docs.google.com/spreadsheets/d/1uk8RjsOo1F9ErQEn_F-4ymHhCVFPgRWEg_65jHbMry8/edit?usp=sharing) -- working document

DISPLAY SOURCE INFO
* Information can be generated from metadata in catalogs and content from digitized publications
* Possible to grab relevant images and text from museum publication pdfs?

PRIVACY
* Have levels of access for public vs internal museum vs library staff use
* This would be needed for certain databases (Central Archives) or sensitive content that we shouldn’t make public (images, personal data).

SUPPORT TRACKING AND/OR ANALYTICS?

### **Audience**
Public, librarians and archivists, researchers, staff

Note: This tool will help users find a broad range of library holdings when doing a search. A user can drill down to specific databases in order to see further descriptions (descriptive metadata, basically) on a particular asset, but this is not a tool for finding detailed information. For that, see “Keyword in Context (Mai)”.

### **Databases & Resources**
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

***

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
