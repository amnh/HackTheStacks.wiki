> ####Use Computer Vision to Explore Darwin's Own "Excised" Notes on Evolution and Piece Them Together

##Background

The digital-images repository of the Darwin Manuscripts Project at AMNH currently holds 25,540 high-resolution digitized images of Charles Darwin's hand-written scientific papers. These include the loose notes that constitute the raw material out of which Darwin wrote _On the Origin of Species_ as well as his 15 other books devoted to solving the riddle of evolution. Many of these digitized images are fragments of no more than one or two pages.

Darwin was in the habit of frequently reorganizing his notes according to the topics that particularly interested him at a given time. This meant, for example, that a page of observations made in 1840 on bees visiting flowers might, in 1850, have been torn apart or cut up into two pieces and each piece put into a separate topical portfolio. One portfolio could be devoted to the behavior of bees and the other to the anatomy of flowers. In an age of only literal cutting and pasting, this was an important way for Darwin to shuffle and organize his thoughts and his observations.

####*Charles Darwin's study with notebooks in foreground*
![Charles Darwin's study with notebooks in foreground](https://github.com/amnh/HackTheStacks/blob/master/challenges/The_Evolution_Of_Darwins_Notes/images/darwin_study_sm.png)

Darwin had several characteristic ways of breaking up a note into separate pieces. His most common procedure was to tear the paper with the aid of a straight edge. Frequently, however, he would use a pair of scissors. The tearing method yielded edges which, at least to the naked eye, are usually indistinguishable from one another—unless he slipped and left an irregular tear. Cutting with scissors would sometimes produce two saw-toothed—hence matchable—edges. Scissors could also yield smooth rounded edges with matching concave and convex pieces. Of all these possibilities, the saw toothed scissor cut may be the most most visually distinctive one.

The challenge is to focus on the cut edges and to devise a computerized tool to (1) detect all the types of cut pages in the Darwin digital repository and (2) to match up pieces of Darwin manuscript that have long been separated. The number of torn or cut fragments is unknown, but one estimate is that out of the total number of images, anywhere from 250-2500 could exist in the digital repository.

The ultimate goal is to digitally reassemble Darwin's notes to understand the chronology and order of his thought process, perhaps to discover how he moved from LaMarck to natural selection. Matching two such long separated pieces of paper can help scholars understand the fine structure and development of Darwin's thinking. In the past, the small number of such matches that have been made relied on the visual memory of the scholar working with the originals and then patiently leafing through page upon page of manuscripts. Nevertheless, the matches that have been made in this tedious manner have, over the years, frequently thrown new light on the patterns and pathways of Darwin’s research. Of course having this kind of tool as a general purpose utility can potentially help solve problems with other manuscripts that have been cut or torn over time, such as effaced and cut [palimpsests](https://en.wikipedia.org/wiki/Palimpsest) like the [Archimedes Palimpsest](http://www.archimedespalimpsest.org/).

---

##Solutions

The potential solutions we are looking for:

* _**Identify Matching Pieces (Create Possible Match Data).**_ Using machine learning / computer vision, try to classify the particular types of edges. Search across the entire collection of 25,540 images (available on site at the hackathon via an external hard drive) and group the images into five folders according to the five edge types, which are illustrated as the selected image types in the challenge repository:

* Saw tooth 
* Curved cut 
* Fuzzy 
* Very fuzzy 
* Torn

Find any matches between images in each of these folders.


* _**Create unified library system API calls.**_ This will require several teams, perhaps working on different collections of unified APIs. You will need to determine what kinds of API calls make sense based on what is available in the REST API documentation for each of the systems, and what the other hackathon challenges may require in terms of API calls.



Visualize strips together - **extra credit

Piecing Together Darwin Manuscript Fragments – An Edge-Matching Tool

* The data are divided into folders that correspond to physical volumes filled with Darwin manuscripts & mounted on acid free paper.
* Each folder corresponds to one DAR volume. Our database is organized on the same basis: 
http://www.amnh.org/our-research/darwin-manuscripts-project/catalogues/union-catalogue/cambridge-university-library
* The image file names give you the DAR volume number as well as the image numbers in the sequence in which the manuscripts were photographed. For example: MS-DAR-00205-00001-000-00047, corresponds to image 47 in the volume DAR 205.1
* Darwin Project staff will translate the image file names into database page numbers.

Search across the entire collection of 25540 images (available on site at the hackathon via an external hard drive) and group the images into five folders according to the five edge types, which are illustrated as the selected images in the challenge repository:

* Saw tooth 
* Curved cut 
* Fuzzy 
* Very fuzzy 
* Torn

Find any matches between images in each of these folders.

Report your results in a spread sheet, where the file names for any two matched images appear in the same row: e.g.

---

##Resources

The DMP website is located at http://www.amnh.org/our-research/darwin-manuscripts-project (darwin.amnh.org). Each image has a unique file name, which is coordinated with a database record in Darbase, the project’s MySQL database. The images and database are located on a server administered by AMNH IT. The original manuscripts are mainly located at Cambridge University Library, with which DMP has been collaborating over the past decade. The Darbase records, which are accessible via a password protected administrative interface, include xml transcriptions of the manuscripts. The image files are c. 2 MB jpegs; each has a 2" ruler.


Example: A page excised from a Darwin notebook. Saw-toothed edge (left) is weakly defined.

Wish List

1. The simplest deliverable would be two lists of image file names: (1) all saw-toothed images found in the repository and (2) all matches of saw-toothed fragments.

2. Expansion of the tool to identification and matching of

a. All scissor-cut edged fragments (saw-toothed, concave, convex, other)

b. All straight-edge torn fragments

c. All irregularly ripped edged fragments.
