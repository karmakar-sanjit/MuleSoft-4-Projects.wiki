# Fetch the Data from Database and perform some orchestration:
* Create two different Databases and within that, there has a table on each of them. One table called _**Student Details**_ consists of three columns – “**_StudentID_**”, “**_Name_**”, “**_Stream_**” and another table called **_Stream Details_** consists of two columns – “_**Stream**_” and “_**Subject**_”. 

* Design a RAML for two different System-APIs, one Process-API and one Experience-API.

* Create two different _System-APIs_ – 
              **_StudentDeails-Sys-API_** and **_StreamDetails-Sys-API_**
  to fetch the data from the respective databases. 

* Create one Process-API that will broadcast to Student Details by calling the _**StudentDeails-Sys-API**_ and _**StreamDetails-Sys-APIs**_. In Process-Layer do some orchestration and the output of the Process layer is in the JSON format and the data looks like –
> [
>     {
>           ‘Name’ : ‘Ranjit Sen’,
>           ‘Subjects’ : [
> 	  ‘Physics’,
>  	  ‘Chemistry’,
> 	  ‘Mathematics’
>            ]
>     }
> ] 

* Create an **_Experience-Layer_** which is defined to expose the end-user to the API. So, we should define and implement the high-level logic in the API. The purpose of this API is to interact with the Process API and process the output to the end-user with the process status.

