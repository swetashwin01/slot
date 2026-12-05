# Ex03 Time Table
## Date:5.12.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
''' <html>
    <head>
        <title>Timetable</title>
    </head>
    <body bgcolor="white">
        <center>
            <h2><img src="/static/logo.png" width="780" height="100" align="center"></h2
        </center>
        <center>
            <h3>Timetable:Revathi K</h3>
        </center>
        <table  cellpadding="9" cellspacing="9" border="8" bgcolor="white" align="center">
            <tr bgcolor="lime">
                <th bgcolor="magenta">Day/Time</th>
                <th>Monday</th>
                <th>Tuesday</th>
                <th>Wednesday</th>
                <th>Thursday</th>
                <th>Friday</th>
                <th>Saturday</th>
           </tr>
            <tr>
                <th bgcolor="cyan">8.00-9.30</th>
                <th bgcolor="red">SNM</th>
                <th bgcolor="blue">CYBER LAW</th>
                <th bgcolor="green">SNM</th>
                <th bgcolor="green">CA</th>
                <th bgcolor="green">FREE</th>
                <th bgcolor="green">FREE</th>
            </tr>
            <tr>
            <th bgcolor="cyan">9.45-11.15</th>
                <th bgcolor="green">FREE</th>
                <th bgcolor="green">CA</th>
                <th bgcolor="purple">FREE</th>
                <th bgcolor="GREEN">CYBER LAW</th>
                <th bgcolor="RED">FREE</th>
                <th bgcolor="GREEN">CDS</th>
            </tr>
            <tr>
                <th bgcolor="cyan">11.30-12.15</th>
                    <th bgcolor="purple">MENTOR MEET</th>
                    <th bgcolor="purple">MENTOR MEET</th>
                    <th bgcolor="BLUE">MENTOR MEET</th>
                    <th bgcolor="purple">MENTOR MEET</th>
                    <th bgcolor="BLUE">MENTOR MEET</th>
                    <th bgcolor="purple">LUNCH</th>
            </tr>
            <tr>
                <th bgcolor="cyan">12.15-1.00</th>
                    <th bgcolor="blue">LUNCH</th>
                    <th bgcolor="blue">LUNCH</th>
                    <th bgcolor="green">LUNCH</th>
                    <th bgcolor="blue">LUNCH</th>
                    <th bgcolor="purple">LUNCH</th>
                    <th bgcolor="purple">MENTOR MEET</th>
            </tr>
            <tr><th bgcolor="cyan">1.15-2.45</th>
                <th bgcolor="red">FREE</th>
                <th bgcolor="green">DE</th>
                <th bgcolor="red">FREE</th>
                <th bgcolor="green">FWAD</th>
                <th bgcolor="blue">FREE</th>
                <th bgcolor="green">FWAD</th>

            </tr>
            <tr>
                <th bgcolor="cyan">3.00-4.30</th>
                    <th bgcolor="green">FWAD</th>
                    <th bgcolor="red">PYTHON</th>
                    <th bgcolor="green">PYTHON</th>
                    <th bgcolor="red">BEEE</th>
                    <th bgcolor="green">PYTHON</th>
                    <th bgcolor="red">PYTHON</th>
            </tr>
            
        </table>
        <br><br>


        <table cellpadding="5"cellspacing="8" border="6" align="center">
            <tr bgcolor="brown">
                <th>S. NO.</th>
                <th>SUBJECT CODE</th>
                <th align="center">SUBJECT NAME</th>
            </tr>
            <tr bgcolor="white">
                <th>1.</th>
                <th>19AI301</th>
                <th>PYTHON PROGRAMMING(PYTHON)</th>
            </tr>
            <tr bgcolor="white">
                <th>2.</th>
                <th>19AI414</th>
                <th>FUNDAMENTAL OF WEB APPLICATION(WEB)</th>
            </tr>
            <tr gcolor="white">
                <th>3.</th>
                <th>19EE305</th>
                <th>BASICS OF ELECTRICAL,ELECTRONICS AND MEASUREMENT ENGINEERING(BEEE)</th>
            </tr>
            <tr>
                <th>4.</th>
                <th>19CS305</th>
                <th>COMPUTER ARCHITECTURE(CA)</th>
            </tr>
            <tr bgcolor="white">
                <th>5.</th>
                <th>19CS418</th>
                <th>CYBER LAW AND COMPLIANCE(CYBER)</th>
            </tr>
            <tr bgcolor="white">
                <th>6.</th>
                <th>19MA211</th>
                <th>STATISTICS AND NUMERICAL METHODS(SNM)</th>
            </tr>
            <tr bgcolor="white">
                <th>7.</th>
                <th>19EE404</th>
                <th>DIGITAL ELECTRONICS(DE)</th>
            </tr>
        </table>
    </body>
</html> 
'''

## OUTPUT

![alt text](<Screenshot 2026-12-05 144112.png>)
## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
