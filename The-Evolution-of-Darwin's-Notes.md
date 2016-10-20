> ####Use Computer Vision to Explore Darwin's Own "Excised" Notes on Evolution and Piece Them Together

##Background

Discovering Darwin's process of writing and note taking. When he developed the theory of natural selection - show how he moved from LaMarck to natural selection.

Darwin would collect torn strips and file them into portfolios (like manila folders) that were organized by topic

Took 4-5 years to piece together another notebook; editing 4 notebooks, along the way they would examine "excised" pages that ended up in different places in the archive

Excised fragments

####*Charles Darwin's study with notebooks in foreground*
![Charles Darwin's study with notebooks in foreground](https://github.com/amnh/HackTheStacks/blob/master/challenges/The_Evolution_Of_Darwins_Notes/images/darwin_study_sm.png)

### Data

Names / Number of notebooks?
* He would number topics in his books
* Marginalia
* Lines on page
* Dates of pages
* Color of pages / fragments
* Database / image catalog with additional metadata
* How many types of paper?
* What is the resolution of images?
* Handwriting analysis?

What is known?

What is the format / cataloging scheme for digitized images, data


### Goals

Identify matching pieces (create possible match data)

Visualize strips together - **extra credit

Piecing Together Darwin Manuscript Fragments – An Edge-Matching Tool

Hackathon Challenge: Darwin Manuscripts Project, AMNH Research Library

Background

The digital-images repository of the Darwin Manuscripts Project at AMNH currently holds 25,540 high-resolution digitized images of Charles Darwin’s hand-written scientific papers. These include the loose notes that constitute the raw material out of which Darwin wrote On the Origin of Species as well as his 15 other books devoted to solving the riddle of evolution. Many of these items are fragments of no more than one or two pages.

Darwin was in the habit of frequently reorganizing his notes according to the topics that particularly interested him at a given time. This meant, for example, that a page of observations made in 1840 on bees visiting flowers might, in 1850, have been torn apart or cut up into two pieces and each piece put into a separate topical portfolio. One portfolio could be devoted to the behavior of bees and the other to the anatomy of flowers. In an age of only literal cutting and pasting, this was an important way for Darwin to shuffle and organize his thoughts and his observations.

Challenge

Darwin had two characteristic ways of breaking up a note into separate pieces. His most common procedure was to tear the paper with the aid of a straight edge. Frequently, however, he would use a pair of scissors. The tearing method yielded edges which, at least to the naked eye, are usually indistinguishable from one another—unless he slipped and left an irregular tear. Cutting with scissors would sometimes produce two saw-toothed—hence matchable—edges. Scissors could also yield smooth rounded edges with matching concave and convex pieces. Of all these possibilities, the saw toothed scissor cut may be the most most visually distinctive one.

The challenge, is to focus on the saw-toothed edges and to devise a computerized tool to (1) detect all the saw-toothed pages in the Darwin digital repository and (2) to match up pieces of Darwin manuscript that have long been separated. The number of torn or cut fragments is unknown, but my estimate is that out of the total 25K Darwin Mss, anywhere from 250-2500 saw-tooths could exist in our digital repository. Hence the challenge is highly focussed.

Significance

Matching two such long separated pieces of paper can help scholars understand the fine structure and development of Darwin’s thinking. In the past, the small number of such matches that have been made relied on the visual memory of the scholar working with the originals and patiently leafing through page upon page of manuscripts. Nevertheless, the matches that have been made in this tedious manner have, over the years, frequently thrown new light on the patterns and pathways of Darwin’s research.

Details The DMP website is located at http://www.amnh.org/our-research/darwin-manuscripts-project (darwin.amnh.org). Each image has a unique file name, which is coordinated with a database record in Darbase, the project’s MySQL database. The images and database are located on a server administered by AMNH IT. The original manuscripts are mainly located at Cambridge University Library, with which DMP has been collaborating over the past decade. The Darbase records, which are accessible via a password protected administrative interface, include xml transcriptions of the manuscripts. Access to the images will be organized through Paul DeLong (pdelong@amnh.org). The image files are c. 2 MB jpegs; each has a 2” ruler.

Example: A page excised from a Darwin notebook. Saw-toothed edge (left) is weakly defined.

Wish List

1. The simplest deliverable would be two lists of image file names: (1) all saw-toothed images found in the repository and (2) all matches of saw-toothed fragments.

2. Expansion of the tool to identification and matching of

a. All scissor-cut edged fragments (saw-toothed, concave, convex, other)

b. All straight-edge torn fragments

c. All irregularly ripped edged fragments.

Submitted by David Kohn, 27 Sept 2016. dkohn@amnh.org, ext 5414