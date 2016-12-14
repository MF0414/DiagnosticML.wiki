#Sprint 1

September 27th
***

* Spent approximately 1h 30 mins finding a good data source for the application. After combing through several online data banks, I found cancer tumor classification data from the University of Washington. There are actually two datasets enclosed, one is pre-1996 where the tumor classification is based mostly on geographical data like symmetry. The 1996 data has more chemical attributes.

September 28th
***

* I researched the medical background, definitions, and context for the attributes in both data sets. These descriptions and annotations were added to a document on the project google drive folder. 2h
* I cleaned the data using an R script on the comma separated values. 1h
* I mapped the field descriptions to the columns in the actual data. 15m
* I exported both versions to csv and Excel csv. (just in case it is needed.) 1m

October 10th
***

* After learning that my partner Chris had apparently withdrawn from the Capstone class, I began to finish work on the Sprint 1 report and research the Web Application aspects of the project that were primarily going to fall to Chris.
I began re-scheduling the sprints to account for the loss. I installed all of the requisite software, including R.NET on visual Studio. I created an Azure account.

# Sprint 2

October 16th
***

* I created a Web app in Azure for the project. 1hr
* I created a SQL Database Server in Azure for the project. 2h(I got confused about how the Sever would be used)

October 29th
***

* I installed Microsoft SQL Server Management Studio and set up the first table with one entry that had "Hello, World!".
* I linked this database with the Azure DB Server and with the Visual Studio Solution. I had the Web app display the Hello, World from the database. 3h

October 30th
***

* I edited the Boostrap GUI tabs, buttons and text to reflect my project.

October 31st
***

* I created a new Github repository, linked the Visual Studio Solution to it and committed it to master. I set up my repository as the source for the Azure Deployment and pulled from Github. The website was thus deployed non-locally. 2h
* I began to move all of the old material from the project google drive shared with my old partner to the Github Wiki.2h

#Sprint 3

November 11
***


* I spent time researching the R.Net language structure. There was recently a new release and the need to create templates to convert arrays to R vectors has been eliminated. 1h
* I created an R script that returns the max, min, and mean of a given vector. I stored this in a new DB table called R_Functions. I found when I tried to use a function called median it would not work because it didn't have access to certain R packages. Need to fix that in the future. 1h 
* I wrote C# code using R.net to fetch, evaluate , and execute the function. When I tried to test it, I found that it could not evaluate the statement because I had not entered line breaks in the data base. After I did this, it worked perfectly. 3h30min


November 12
***


* I created tables for the flat files in the database. I had to reformat one of them because it was unreadable for some reason. Doing the process again fixed it. 1h
* I began to create 2 separate forms to correspond to the attributes in  the data sets. I began with a .aspx file and after working in that, I realized I could do it easier in the view cshtml using html directly in the view with an accessory javascript file. This involved some reworking of the code. 2h30min
* I connected javascript and css to code and edited css to look more presentable but not finished. 1h30min


November 13
***


* I originally conceived of adding radio buttons that would show either the pre-1996 form or the post-1996 form depending on the selection. This took much more time than I expected. I found that (for the most of the time) a javascript file can only edit certain elements in the html hierarchy. I may just end up making two pages, one for each classifier, because this has been a black hole of resources. 4h
* I edited the css to try to create a hidden class to help execute the hiding of non-selected forms. Worked unpredictably. 1h
* Azure classifier page now returns an error. I looked for a cause and I still can't figure out what the problem is because the app works on local tests. It may be related to billing. 1h


November 14
***
* I found that the problem is coming from connection to the database. When I restart the app, it will at times work, and other times not. 30min


#Sprint 4

December 1st
***
* The problem is not coming from the database. I figured out how to change to code to allow verbose error messaging and it turns out that Azure cannot find the installation of R base. 3h
*The support boards for R.net suggested installing both 32 and 64 bit binaries of R and making sure the path was including them. I tried this in several ways and times and it did not fix it. 3h
* Apparently this is a known issue and R.net relies on volunteers so there is little chance of real assistance. I have decided to build classifiers from scratch to ensure functionality. I began researching the best option. 4h 


December 3rd
***
* I found that much of my MVC implementation was just plain wrong. I spent all day looking over tutorials and trying to fix my mistakes. I realized that I had been consistently trying to do the work of 2 views/models/controllers in one and it was starting to show problems. 9h

December 4th
***

* I have what I believe is a more robust version of the MVC after some final touches. 3h
* I tried getting R to work on azure one last time. It did not. 1h
* I began building the classifiers. I started by preprocessing the data sets using set logic to find standard statistical metrics needed for bayesian classification. 5h

December 5th
***

* I kept working on writing the classifier logic in C#, using the pre-proccessed data stored in the DB. Finished at the end of the night.9h


December 6th
***

* I created both results views so I could begin testing the classifiers. 1h
* I sent back test results I knew the answers to check for functionality. 1h
* I took the 50 test cases for each and tested them all on their respective classifier. 4h
* I began adding highcharts.net and built 4 results charts and added them to the view controller.3h

December 7th
***

*I finished up the results charts. 1h
*I wrote the about section and cleaned up small graphical errors on the website. 45min 


Total Time for Sprint 4:  45h45min 
