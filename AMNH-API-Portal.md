##API Portal

###Background

Since its inception, the AMNH Research library has been generating significant amounts of data pertaining to the Museum’s historic halls, exhibitions, expeditions, scientific departments, publications, rare materials and ephemera. In recent years, the Research Library has focused on digitizing its collections and making much of the digital content available online using open source applications and open data standards.

Making the Research Library’s digital content available in machine-readable data and accessible via an API not only enables data sharing within AMNH, but allows for other institutions to leverage our digital assets to enrich their own collections and make valuable connections to related content. 

###The Challenge Part 1 – Library API

/Create a single Library API./

The following library applications should be included:

* [Omeka](http://images.library.amnh.org/digital/)
* [DSpace](http://digitallibrary.amnh.org/)
* [WordPress](https://images.library.amnh.org/hiddencollections/)
* [Sierra](http://libcat1.amnh.org/)
* [xEAC](http://data.library.amnh.org:8082/orbeon/xeac/)
* [ArchivesSpace](http://lbry-web-006.amnh.org:8080/)

Example API Portals:
* NYPL's Digital Collections API:   [[http://api.repo.nypl.org/][http://api.repo.nypl.org/]]
* Serials Solutions API: [[http://api.summon.serialssolutions.com/][http://api.summon.serialssolutions.com/]]
* DPLA API: [[https://dp.la/info/developers/codex/][https://dp.la/info/developers/codex/]]
* NASA API: [[https://api.nasa.gov/#getting-started][https://api.nasa.gov/#getting-started]]
* BHL API: [[https://biodivlib.wikispaces.com/Developer+Tools+and+API][https://biodivlib.wikispaces.com/Developer+Tools+and+API]]

*The Challenge Part 2 – AMNH API Portal*

Create a repository for any API’s created during the Hackathon and for pre-existing Research Library APIs.  

This repository will be a prototype for a Museum-wide API portal for any Museum department to park APIs, along with relevant documentation. 

The resulting code for the API Portal may be shared with the wider world in hopes that similar institutions can may adopt a similar solution for opening their data. 

*Audience*

Public, librarians, archivists, researchers, developers, educational institutions and AMNH staff.
This tool will broaden the access of our data and diversify the ways in which people may interact with it.  Additionally, similar institutions may adopt our code base for the API portal or for combining resources into a single API. 

*Wish List*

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

*Databases & Resources*

*AMNH DSpace Digital Repository*
[[http://digitallibrary.amnh.org/][http://digitallibrary.amnh.org/]]
DSpace OAI Harvesting
[[http://digitallibrary.amnh.org/oai/request?verb=Identify][http://digitallibrary.amnh.org/oai/request?verb=Identify]]
SWORD
[[https://www.digitallibrary.amnh.org/sword/][https://www.digitallibrary.amnh.org/sword/]]

*Sierra – Library OPAC*
[[http://libcat1.amnh.org/][http://libcat1.amnh.org/]]
Documentation:
The Sierra REST API documentation, including tips on getting started, is available at [[https://sandbox.iii.com/docs][https://sandbox.iii.com/docs]]
important first step is generating an API key specific to your system - the API key is a part of the credentials needed to access data via the Sierra API. You'll find information on how to do so on the following Sierra Web Help page: [[http://csdirect.iii.com/sierrahelp/Default.htm#sadmin_other_webapps_api.html][http://csdirect.iii.com/sierrahelp/Default.htm#sadmin_other_webapps_api.html]]
Anyone with 1052 (API Consumers Administration) permission may generate API keys – they can be set to expire or not to expire
To access the interactive documentation on your server, use this URL: [[https://libcat1.amnh.org/iii/sierra-api/swagger/index.html][https://libcat1.amnh.org/iii/sierra-api/swagger/index.html]]
Also, we have recently launched a developer portal with a user forum feature that will be the ideal place to get crowd sourced assistance for many API questions. You can sign up at [[https://developer.iii.com][https://developer.iii.com]]

*xEAC*
[[http://data.library.amnh.org:8082/orbeon/xeac/][http://data.library.amnh.org:8082/orbeon/xeac/]]
Documentation for API?
Dependency: email Ethan Gruber regarding API - does EXIST have an API

*ArchivesSpace*
[[http://lbry-web-006.amnh.org:8080/][http://lbry-web-006.amnh.org:8080/]]
Documentation on ArchivesSpace API
[[http://archivesspace.github.io/archivesspace/api/][http://archivesspace.github.io/archivesspace/api/]]

*AMNH Digital Special Collections – Omeka site*
[[http://images.library.amnh.org/digital/][http://images.library.amnh.org/digital/]]
Administrator may issue API key and manage permissions for keys issued
Documentation on the Omeka API
[[https://omeka.org/codex/Managing_API_Settings][https://omeka.org/codex/Managing_API_Settings]]

*Hidden Collections – WordPress site Version 4.6.1*
[[https://images.library.amnh.org/hiddencollections/][https://images.library.amnh.org/hiddencollections/]]
WP REST API - plugin
[[https://wordpress.org/plugins/json-rest-api/]]