> ####Use Computer Vision, Shape and Object Recognition to Tag Images with Richer Metadata

##Background

[Digital Special Collections (Omeka)](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#digital-special-collections-omeka) is an ongoing effort to provide Museum staff, researchers, and the general public with access to the rich Photographic Collection in the Museum's Library of over a million images. More than 18,000 images are currently cataloged and public, with more added each week and assigned to 15 named collections, thus far, and a larger general collection. There are images from all of the topics in the natural sciences including ethnology. The Photographic Collection chronicles the history of scientific study and exploration by Museum staff around the globe since the Museum's founding in 1869. Images document field work, expeditions, science education, specimens, and exhibition preparation. Cataloging this volume and range of data with standards and controlled vocabularies is a unique and specialized effort within the Library's digitization program.

![](https://github.com/amnh/HackTheStacks/blob/master/challenges/Find_The_Hidden_Object/images/bandolier.png)
_**Object numbered 50.1, 1408 in a field notes sketch, from Omeka, and in Anthropology respectively**_

Some images are part of collections that have a large amount of historical data to organize, and some images have no data at all. In many cases research must be done by image catalogers using a variety of Museum and Library sources. Using clues, such as location or date from the image source, the cataloger goes to the [AMNH Anthropology Collections Database](https://anthro.amnh.org/collections) and searches on available data, such as object name, material, culture name, or geographic location, to locate an item. And for items with a specimen number, cross-referencing is done in the aforementioned Anthropology database. In both cases, data are verified and/or entered into an image record in Omeka. Correctly identifying and naming images of specimens, artifacts, exhibits, and field work is an essential task for making images searchable and creating context throughout the Museum's science topics and its history.

The Anthropology Collections Database has images of many of the same items for which the Library has images, but the Anthropology database has more comprehensive and reliable data. Images in the Library's Omeka that include a specimen number are most helpful, and are then manually verified by catalogers against the Anthropology Database. Conversely, many Library images do not include specimen numbers, such as images of expeditions and exhibits. Catalogers would benefit from a more automated method to identify artifacts in images and to verify library data through the Anthropology Collections database. It would be helpful if our software could recognize objects and specimen numbers to connect data between Digital Special Collections (Omeka) and Anthropology Collections Database. _Ultimately, we want to discover the gaps between our database and the Anthropology database and enhance our data in Omeka wherever possible._

DSC http://images.library.amnh.org/digital/item/3549

Anthropology https://anthro.amnh.org/collections
Enter number [50.1/1408]50.1/1408 into the search if the link doesn't take you directly to it. 
When you arrive at the Anthro page you can choose manuscript entry or textile tag/card. The drawing is there. 

---

##Solutions

* Connect with and utilize data from the Anthropology Collections Database into DSC (Omeka).
* Recognize objects for which there is no data in Omeka and suggest possible matches for object name, material, design, or technique and utilize the data available.
* An interface for a cataloger to utilize data from Anthropology
* An interface for a researcher to link out to other resources as well as discover "similar items"
* Create a system which links to additional resources and possibly provide a Museum location if an item is on exhibit.
* Connect Anthropology image records with Library images. (pending collaboration and access to Anthropology systems)

---

##Resources

* [Digital Special Collections (Omeka)](https://github.com/amnh/HackTheStacks/wiki/Online-Resources-And-Data-Sets#digital-special-collections-omeka)
* [Anthropology Collections Database](https://anthro.amnh.org/collections)
* [Expedition Names](http://images.library.amnh.org/hiddencollections/wp-content/uploads/2011/12/MASTER_amnhExpeditions_20140618.pdf)
* Spreadsheets of Museum department staff over time? 
* (EAC records in xEAC forthcoming, via Iris)
* Google Vision API - https://cloud.google.com/vision/
* Facebook DeepMask and SharpMask - https://github.com/facebookresearch/deepmask
