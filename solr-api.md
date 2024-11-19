# LabCAS Solr API

LabCAS uses the [Solr](https://solr.apache.org) search engine in order to store, search, and retrieve metadata for the science data in the [EDRN](https://edrn.nci.nih.gov/) [Cancer Biomarker Commons](https://edrn-labcas.jpl.nasa.gov/). LabCAS also provides an API that lets authenticated EDRN users run searches on that API. This document will help you get started with this API.

The intent of this documentation is _not_ to replace Solr's documentation. You are encouraged to read the [Solr Standard Query Parser](https://solr.apache.org/guide/solr/latest/query-guide/standard-query-parser.html) documentation to learn how to construct queries for Solr. Some example queries will be given at the end of this document.

We'll be using Postman in this document to make queries to the LabCAS Solr API, as it takes care of formulating URLs, quoting parameters, and so forth. Postman can also generate code for Python, C#, Java, etc., as well as for the `curl` command, so it serves as a nice umbrella technology.


## Installing Postman and Setting Up Your EDRN Password

First, [download and install Postman](https://www.postman.com/downloads/). Postman is free software. There is also a web version, but for this document we'll use the desktop version.

Launch Postman for the first time, and in the lower-right, in the bottom status bar, click "⌂ Vault". The "vault" is where we'll store your EDRN username and password.

The first time you do this, you'll be prompted to encrypt your vault. That's a good security measure, so go ahead and click the Encrypt button. You'll get a "vault key" which you can use to unlock your vault in the future. You can save this key (a long hexadecimal number) in a safe place such as your password manager. Finally, press "Open Vault".

In the table of vault secrets, click "Add new secret" and name it `edrn_username`. For the value, put in your EDRN username. Under "Allowed Domains", enter `https://edrn-labcas.jpl.nasa.gov`

Repeat this, but for the next secret call it `edrn_password`. For the value, put in your EDRN password. Use the same "Allowed Domain".

Finally, close the vault by clicking the ⤫ in the tab bar at the top.


## Importing the LabCAS Solr API "Postman Collection"

We have created a Postman Collection that describes the LabCAS Solr API. With this, you won't have to worry about setting the URL, authorization, or query parameters. 


## Troubleshooting

## AI