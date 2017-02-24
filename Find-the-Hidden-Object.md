> ####Use Computer Vision, Shape and Object Recognition to Tag Images with Richer Metadata

##Hackathon Findings

Hackathon team Image ArtifCats created a solution that would recognize and link elements of objects within images and link data between the Museum's Library Image Database, Digital Special Collections (Omeka) and the Anthropology Collections database.  

The goal, using specimen numbers and object recognition, was to link data with pictures between the two departments with assets in 2 different databases. The result potential is quite rich with an opportunity to link thousands of artifact images in Anthropology with thousands of expedition photos in the Library.  To create a solution that would meet this potential, future attempts at creating this bridge of context would need to incorporate additional key elements for the hackathon team. Perhaps a more comprehensive discussion regarding expeditions and related collections, as well as defining each DC field within Digital Special Collections, would help capture more access points from which to find relationships, such as date, creator/photographer, location, and cultural context. This will allowed for greater and more widely applicable solutions more representative of the collections. _Future events might solve this issue by incorporating 2 presentations, a brief first challenge introduction to the entire participant group, followed by a second more detailed presentation to the participants who selected the challenge. This detailed session could have included a discussion of all access points within the image records and an explanation of how missing data could be found using other various fields as clues to greater context. _(In Process)

##Hackathon Projects

* [Image ArtifCats](https://github.com/HackTheStacks/ImageArtifcats) and its [presentation](https://docs.google.com/presentation/d/1kuj-l0sENOyYHcobQ6fzM0OtamjIBFHsZnV6shHZh_g/edit?usp=sharing)

##Background

[Digital Special Collections (Omeka)](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#digital-special-collections-omeka) is an ongoing effort to provide Museum staff, researchers, and the general public with access to the rich Photographic Collection in the Museum's Library of over a million images. More than 20,000 images are currently cataloged and public, with more added each week and assigned to 15 named collections, thus far, and a larger general collection. There are images from all of the topics in the natural sciences including ethnology.

![](https://github.com/amnh/HackTheStacks/blob/master/challenges/Find_The_Hidden_Object/images/ftho_example_0.png)

The Photographic Collection chronicles the history of scientific study and exploration by Museum staff around the globe since the Museum's founding in 1869. Images document field work, expeditions, science education, specimens, and exhibition preparation. Cataloging this volume and range of data with standards and controlled vocabularies is a unique and specialized effort within the Library's digitization program.

![](https://github.com/amnh/HackTheStacks/blob/master/challenges/Find_The_Hidden_Object/images/ftho_example.png)
_**Object [shuswap basket](https://anthro.amnh.org/anthropology/databases/common/public_access.cfm?database=mixdata&object_list=16%2F4681&buttonSubmit=Search) in [this photo](http://images.library.amnh.org/digital/item/42957) and [winter dress](https://anthro.amnh.org/anthropology/databases/common/public_access.cfm?database=mixdata&object_list=70%2F8494&buttonSubmit=Search) in [this photo](http://images.library.amnh.org/digital/item/1677)**_

Some images are part of collections that have a large amount of historical data to organize, and some images have no data at all. In many cases research must be done by image catalogers using a variety of Museum and Library sources. Using clues, such as location or date from the image source, the cataloger goes to the [AMNH Anthropology Collections Database](https://anthro.amnh.org/collections) and searches on available data, such as object name, material, culture name, or geographic location, to locate an item (this database is available for you in the challenge repo in the file _**anthro_web_public.zip**_). And for items with a specimen number, cross-referencing is done in the aforementioned Anthropology database. In both cases, data are verified and/or entered into an image record in Omeka. Correctly identifying and naming images of specimens, artifacts, exhibits, and field work is an essential task for making images searchable and creating context throughout the Museum's science topics and its history.

![](https://github.com/amnh/HackTheStacks/blob/master/challenges/Find_The_Hidden_Object/images/bandolier.png)
_**Object numbered 50.1/1408 in a [field notes sketch](https://anthro.amnh.org/anthropology/databases/common/card_page.cfm?catno=50.1%2F1408), from [Omeka](http://images.library.amnh.org/digital/item/3549), and in [Anthropology](https://anthro.amnh.org/anthropology/databases/common/public_access.cfm?database=mixdata&object_list=50.1%2F1408&buttonSubmit=Search) respectively**_

The Anthropology Collections Database has images of many of the same items for which the Library has images, but the Anthropology database has more comprehensive and reliable data. Images in the Library's Omeka database that include a specimen number are most helpful, and are then manually verified by catalogers against the Anthropology Database. Conversely, many Library images do not include specimen numbers, such as images of expeditions and exhibits. Catalogers would benefit from a more automated method to identify artifacts in images and to verify library data through the Anthropology Collections database. It would be helpful if software could _**visually recognize objects and specimen numbers**_ to connect data between Digital Special Collections (Omeka) and the Anthropology Collections Database. Ultimately, the goal is _**to discover the gaps between our Omeka database and the Anthropology database and enhance our data in Omeka wherever possible.**_

---

##Solutions

* _**Vision match human assisted training system.**_ Use computer vision to recognize objects for which there is no data in Omeka and suggest possible matches for object name, material, design, or technique and utilize the data available. Allow a human to indicate actual matches.

* _**Interface prototype for data merging between Anthropology and Library.**_ Connect with and utilize data from the Anthropology Collections Database into Digital Special Collections (Omeka). This could include an interface for a cataloger to utilize data from Anthropology; something that pulls up the data from a match and allows a cataloger to enter it into DSC (Omeka).

* _**Connect Anthropology image records with Library images.**_ Perhaps an interface for a researcher to add metadata links out to other resources as well as discover "similar items" (visually or characteristically). Could add links to additional resources and possibly provide a Museum location if an item is on exhibit.

---

##Resources

* [Digital Special Collections (Omeka)](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#digital-special-collections-omeka)
* [Starting matched data set](https://github.com/amnh/HackTheStacks/blob/master/challenges/Find_The_Hidden_Object/data/Find_the_Hidden_Object_Data_Set.csv)
* [Anthropology Collections Database Search](https://anthro.amnh.org/collections)
* Anthropology DB records (see the challenge directory in this repository)
* [Expedition Names](http://images.library.amnh.org/hiddencollections/wp-content/uploads/2011/12/MASTER_amnhExpeditions_20140618.pdf)
* [EAC records in xEAC](https://github.com/amnh/HacktheStacks/wiki/Online-Resources-And-Data-Sets#amnh-library-authorities-xeac)
* [Google Vision API](https://cloud.google.com/vision/)
* [Facebook DeepMask and SharpMask](https://github.com/facebookresearch/deepmask)
* [ClarifAI](https://www.clarifai.com/)