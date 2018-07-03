<h1>Welcome to the PASA wiki!</h1>

Here is the basic overview of the files: 

Data is stored in the following formats :
<ol>
<li><b>HTML</b></li>
<li><b>JSON</b></li>
</ol>

The <b><i>HTML_PARSED</b></i> folder contains the HTML scraped files off ERP.They contain data of the courses offered by different departments.

<b><i>JSON_SUBJECTS</b></i> folder contains the above data scraped into a JSON format.

The <b><i>TIMETABLES_HTML</b></i> folder contains the HTML data of timetables of different departments year wise.

The <b><i>TIMETABLES_JSON</b></i> folder contains the JSON data of timetables of different departments year wise.

<h2>CODE : </h2>
<ul>
<li>subjects2html.py : scrapes erp using requests and saves all additionals' data into HTML_PARSED</li>
<li>subjects_html2json.py : converts above data into JSON format into JSON_SUBJECTS<br /></li>
<li>timetable2html : scrape department and year wise timerable data to html using webdriver automation.
The need to use selenium for this step is that simple request parsing of ERP results in restricted access to the timetable links.As we do not have the permission,we'll have to scrape by imitating the way we browse.

</li>

<li>
timetable2json.py : converts above data to JSON format.The format is : 

For each day the day is divided into 9 '1-hour' slots and the data is stored in a binary array with 1 meaning free slot.
</li>
<li>
slots_autumn2json.py & slots_spring2json.py : Manually the data is fed in a dictionary by observing the academic calendar(You can use a Convolutional Neural Network for this scraping if you're into something cool :) ) and saved in slots.json(for spring semester) and slots_autumn.json files.

For each slot,the data is stores it's name and a dictionary for each day for which the slot operates and the array of slot numbers during which it is active in the day.
</li>
<li>
main.py : Use all the above data and make the app work :)
</li>
</ul>

<h2>ISSUES/TODO: </h2>

<ul>
<li>Add dual degree courses to the data list (Currently works only till 3rd year of Dual Degree students)</li>
<li>Check the conflict in the courses offered between this <a href = "https://erp.iitkgp.ac.in/Acad/timetable_track.jsp?action=second&dept=MA">link</a> and what one sees upon logging into ERP(To use this link you'll have to login into ERP in your current browser session).

The courses in the two are different although I find that the page loads the data in a frame referencing the above link.
</li>
</ul>