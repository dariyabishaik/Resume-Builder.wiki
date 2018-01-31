                                      **RESUME BUILDER PROJECT**

                                                   
                                            Team Members
                                                by
                                           Sk. Dariyabi
                                           T.N.V Swatha



OBJECTIVE:
 1.Create web pages to display resume of individuals on clicking profiles.
 2.Add responsiveness to the pages,so that it can be  viewed in various devices i.e;  mobile,tablet and desktop.

ABSTRACT: 
 1.The project deals about creating web pages related to resume building.profiles are displayed and on clicking image the respective profile  of the individual resume are displayed in next page.
2.The responsiveness is added by  using viewport,flexbox,media queries.
3.The main web page is displayed using card view concept.


SETTING UP ENVIRONMENT:

ATOM(Text Editor):- 
 By using ATOM text editor resume builder project is developed.
 ATOM is a free and open-source and developed by GitHub.
     
 1.Windows  ATOM Installer:
   Go to atom.io.
   Click the Download Windows Installer button.
   Run the downloaded AtomSetup.exe file.
   Atom will launch once the installation completes.
   Atom will automatically update when a new version is available.

Fig 1.1: Fig1.1: Install ATOM text editor Download it.
          ![click me](https://drive.google.com/open?id=1Lwn-PtwxTc3iH1EqaXhv9SS7FBhbAA7Q)
         
2 Install packages:-
           Open up the Settings View using Ctrl+,  click on the "Install" tab and type your search query into the box under Install Packages.

Fig2.1 After install ATOM- 
         All of the packages will come up with an "Install" button. Clicking that will download the package and install it. 

Fig 2.1.2 installation of packages:
     ![click me](https://drive.google.com/open?id=1t87pZITDDKBTyQamEIdN0aexUls0TlBj)

Fig 2.1.3 Clicking on install will install the theme and make it available in the Theme dropdowns as we saw in changing the theme.
![click me](https://drive.google.com/open?id=1GAj0x5JGjldPHsnHyfwe2aBCm6aUQI_E)

GitHub:-
 GitHub is a web-based hosting service for version control using git.
It is a free repository and is  commonly used to host open source software projects.
Projects on GitHub can be accessed and manipulated using the standard Git 
            Command-line interface.
1.Installing GitHub:
Visit the GitHub Desktop download page.
Choose Download for Windows.
In your computer's Downloads folder, double-click GitHub Desktop.
In the pop-up window, click Install.
After the program has been installed, click Run.
Fig:1.1:Download Git for windows.
![click me](https://drive.google.com/open?id=1Ki6E0fZexRKLvHDk4fc7E_iLKf7z5N3M)

Fig:1.2: Install Git setup file.
![click me](https://drive.google.com/open?id=1D0wCxHhj7P7baIL7FnCC7Q6waK4OxlzY)

2. Steps for Uploading Project into GitHub Repository:
Open GitHub,create a new repository and copy url,create or open a project folder on desktop(open with Git Bash Here).
             2.1:-git clone  url      
          2.2:-ls
3. Move project files into new repository folder:
   3.1:cd Project Folder name
4. list of files:
   4.1:ls
5. git add -A
6. git commit -am “option-msg”
7. git status
8. git log
9. Generate a secure key: ssh-keygen 
10. cat copy above folder path
   10.1:open settings in github(ssh and gps keys)
11. ssh -T git@github.com
12. git push origin master
  12.1:open github->settings->git pages->source->master branch->save->copy url->upload file.


Open GitHub,create a new repository and copy url,create or open a project folder on desktop(open with Git Bash Here).
Fig:2.1
![click me](https://drive.google.com/open?id=1jMzChQwrSIc14bPD5Z9Acx018lgfzgen)


Fig:2.2: Download https link and git clone






Fig:2.3:Open GitHub,create a new repository and copy url,create or open a project folder on desktop(open with Git Bash Here).
             2.1:-git clone  url      

Fig:2.3:Move project files into new repository folder:



Fig:2.4:
Git status command displays the state of the working directory and the staging area.
A git log is a running record of commits.




Fig:2.5:Generate a secure key: ssh-keygen 
cat copy above folder path(/c/users/admin/.ssh/id_rsa.pub)
   10.1:open settings in github(ssh and gps keys)


Fig:2.6:Copy ssh-rsa key added to github(ssh and gps keys)




Fig:2.7: Add new key open settings in github(ssh and gps keys):








Fig:2.8:ssh -T git@github.com
Key changed to Green color


Fig:2.9:uploading files into github 

Fig:2.10:git push origin master
  12.1:open github->settings->git pages->source->master branch->save->copy url->upload file.






Technologies Used:
HTML(HyperText Markup Language)
CSS(Media Queries and Flexboxes)
Javascript
JSON

System Specifications:
Ram            :  512mb
Hard Disk   :  10Gb
Browser     :  Chrome
           


PROJECT DESCRIPTION: 
                          Resume Builder Project is developed by using technologies like html,css(flexboxes),JSON,JS.The front View  displays like Card View and details are displayed.when the image clicks it navigates to the respective CV’s are displayed.Resume file contains all the details like Biographical data,Employment history,personal,Educational Qualifications,Academic Projects and Achievements.


Data Flow chart:





SOURCE CODE:

1.Front View Code:-

1.1 index.html:-

    <html>
    <head>
	    <meta name="viewport" content="width=device-width,initial-scale:1.0">
        <link rel="icon" href="images/resume.jpg">
        <body>
          <h1 class="col-1">RESUME BUILDER</h1>
            <div class="flex">
               <div>
                   <a href="resume.html"><img src="images/s2.jpg" alt="T.N.V.SWETHA" class="img"></a>
                     <h3>T.N.V.SWETHA</h3> 
                     <h3>Trainer cum Developer</h3>
                     <h3>PWA TEAM</h3>
                     <h3 style="color:green;font-size:20px">APSSDC</h3>
                </div>
         <div>
                <a href="resume1.html"><img src="images/dariyabi.jpg" alt="SK.DARIYABI" class="img"></a>
               <h3>SK.DARIYABI</h3> 
               <h3>Trainer cum Developer</h3>
               <h3>PWA TEAM</h3>
                <h3 style="color:green;font-size:20px"><b>APSSDC</b></h3>
           </div>
       </div>
  </body>
  </html> 



1.2 CSS Styles:-

            .flex{
              display:flex;
              flex-direction:row;
              justify-content:center;
              padding:1%;
              margin:1%;
              flex-wrap:wrap;
          }
          img{
              border-radius:15px 50px;
             }
          .flex>div{
                    margin:2%;
                    padding:2%;
                    border:1px solid #000;
                    box-shadow:3px 3px 3px 1px #000;
                    text-align:center;
                   }
            .col-1{
                    width:100%;
                    color:red;
                    text-align:center;
                  }
          @media only screen and(max-width:320px){
          [class*="col-"]{
          width:100%;
          }
        }
          @media only screen and(max-width:768px){
          [class*="col-"]{
          width:100%;
          flex{
                 font-size:100%;
                 width:100%;
              }
  }
   </style>


 Front View:-










 2.Resume file code:
        
       2.1 Html Code:-
  
            <!DOCTYPE html>
            <html>
            <head>
            <meta name="viewport" content="width=device-width,initial-scale:1.0">
 <link rel="icon" href="images/dariyabi.jpg">
    </head>
       <body>
         <center> <h1>RESUME</h1></center>
         <div class="col-2">
          <div class="flex">
          <img src="images/dariyabi1.jpg" alt="dariyabi">
                    <div><h1><center>SK.Dariyabi</center></h1></div>
                  </div>
           </div>
         <div class="col-3">
         <div class="flex"><div>
         <h3>CAREER OBJECTIVES:</h3>
         <p style="text-align:left"> To establish myself in the field of fast growing TECHNICAL                      and CORPORATE world, to gain valuable additions in my career and to enhance my technical and managerial skills at most to contribute in the growth of the company and mine is well.
          </p>
         <div class="ed">
           <h3>QUALIFICATIONS:</h3>
                  <div id="ed">
             </div></div>
            <h3>
MY ACHIEVEMENTS AND CO-CURRICULAR ACTIVITIES:</h3>
    <ol class="ol">
o   Participated in various awareness camps and debate competitions.</br>

o   Acted as an organizer for Fest that was held in my college.</br>

o   Participated in workshop conducted by National Small Industries Corporation Limited.</br>

o   I am NCC cadet

</ol></p>
<h3>STRENGTHS:</h3>
<ol class="ol">
•   Good grasping power.</br>
•   Eagerness to learn and try new things.</br>
•   Ability to adjust myself in any situation.</br>
</ol></p>
<h3>AREA OF INTERESTS:</h3>
    <ol class="ol">

•   Internet of Things(IOT).</br>
•   Big Data.</br>
</ol></p>
<h3>SOFTWARE/HARDWARE PROFICIENCY:</h3>
    <ol class="ol">

Languages           :   C, C++,JAVA.</br>
Operating Systems   :   WINDOWS XP, LINUX</br>
Web Technologies    :   HTML.</br>

</ol>
<h3>ACADEMIC PROJECTS:</h3>
        <ol class="ol">

1.  M.Tech 
              Project Title : Detection of provenance forgerry packet drop attacks in wireles sensor networks.</br>

2.  B.Tech
               Project Title: E-notes.
</ol>
    <h3>INTERNSHIP:</h3>

            <p style="text-align:left">1.Internship in Andhra Pradesh State Skill Development Corporation for 6 months(APSSDC).</p>
<h3>PERSONAL PROFILE:</h3>
    <ol class="ol">

          Date of Birth            :    11th october 1994</br>
          Gender                   :    Female</br>
          Father’s Name            :    SK.Hussain.</br>
          Nationality              :    Indian</br>
          Languages known          :    Telugu and English</br>
          Hobbies                  :    Listening to music, Cooking. </br>
          Address                  :    Visakhapatnam
                                        Pin-530026.
</ol>
   <h3>DECLARATION:</h3>
    
    <p style="text-align:left">I,hereby declare that all the information provided me regarding my educational qualification and personal information is true to the best of my knowledge and I bear all the responsibilities of any possible discrepancies.</p>

</p>
<p style="text-align:left">Date:17/01/2018</p>
<p style="text-align:left">Place:Tirupathi</p>
<p style="text-align:right">SK.Dariyabi</p>
</div>
</div>
</body>
</html> 

 
 2.2 CSS Code:-
                   
          <style>

       .flex{
             display:flex;
             flex-wrap:wrap;
             justify-content:center;
            }
       .flex>div{
                 width:90%;
                 text-align:left;
                 Justify-content:center;
                }
             h3{
                width:100%;
                background:#000;
                box-shadow:3px 3px 3px #ddd;
                padding:0.3%;
                color:#fff;
              }
              .col-1{width: 100%;}
              .col-2{width:30%;      text-align:center;box-shadow:2px 2px 2px #ddd;}
              .col-3{width:70%;box-shadow:3px 3px 3px #ddd;}

            [class*='col-']{
              float:left;
                       }

        @media only screen and (max-width:768px){
        [class*="col-"]{
        width:100%;
      }
    }

    @media only screen and(max-width:320px){
    [class*="col-"]{
        width:100%;
        ol{
          font-size:60px;
        }

   }
   @media only screen and(max-width:480px){
    [class*="col-"]{
        width:100%;
        ol{
          font-size:60px;
        }
    }
    .p{
          width:50%;
          text-align:left;
          box-shadow:3px 3px 3px #ddd;
          font-size:18px;

      }
      .table,th,td{
                     border:1px solid;
                     text-align:left;
                     width:20%;
                    }
           .ol{
                text-align:left;
               }
              .img{
                      text-align:right;
                      width:50%;
                     }
                    .ed{
                         text-align:left;
                         }
             </style>

          

   2.3 JSON Code:-
                          <script>
               var education={
                   "degree" : ["M.Tech(C.S.E)","B-Tech(C.S.E)","Inter","SSC"],
                            "NameofColl" : ["GVPCOE","GVPCEW", "GOVT PLOYTECHNIC","ZPH HIGH SCHOOL"],
"location" : ["Vizag, Andhra Pradesh","Vizag, Andhra Pradesh","Vizag, Andhra Pradesh","Vizag, Andhra Pradesh"]
     }
     
for(i in education.degree){
               document.getElementById('ed').innerHTML+="<b>"+education.degree[i]+"</b><br>";
    document.getElementById('ed').innerHTML+=education.NameofColl[i]+"<br>";
    document.getElementById('ed').innerHTML+=education.location[i]+"<br><br>";  
            }
         </script>

  2.4 JS:-
        <div id="ed">
        <script>
       var education={
"degree" : ["M.Tech(C.S.E)","B-Tech(C.S.E)","Inter","SSC"],
"NameofColl" : ["GVPCOE","GVPCEW", "GOVT PLOYTECHNIC","ZPH HIGH SCHOOL"],
"location" : ["Vizag, Andhra Pradesh","Vizag, Andhra Pradesh","Vizag, Andhra Pradesh","Vizag, Andhra Pradesh"]
}
</script>

Viewport Tag:-
The viewport is the user's visible area of a web page.
The viewport varies with the device, and will be smaller on a mobile phone than on a computer screen.
Before tablets and mobile phones, web pages were designed only for computer screens, and it was common for web pages to have a static design and a fixed size.

            <meta name="viewport" content="width=device-width,initial-scale:1.0">


Media Queries:-
Media Queries is a css3 module allowing content rendering to adapt to conditions such as screen resolution (e.g. smartphone screen vs. computer screen).
A media query consists of a media type and one or more expressions, involving media features, which resolve to either true or false.

@media only screen and(max-width:320px){
   width:100%;
   }
@media only screen and(max-width:768px){
   width:100%;
   }

    [class*="col-"]{
	width:100%;
}

Favourite icon:-
When a user bookmarks a specific Web page, that Web page loads a customized icon into the user's browser
The favicon is displayed next to the Web site's name.

<link rel="icon" href="images/resume.jpg">

Resume File:-























HTML TAGS:
1.<!DOCTYPE html>:



2.<html>: The html tag indicates that everything between <html> and </html> is code that conforms to the standards of the type of HTML dictated by the doctype declaration .

3.<head>:  The <head> element is a container for all the head elements. The <head> element can include a title for the document, scripts, styles, meta information, and more.

4.<style>: The HTML <style> tag is used for declaring stylesheet within your HTML document. The <style> tag is supported in all major browsers.

5.Flexbox: The CSS3 Flexible Box, or flexbox, is a layout mode intended to accommodate different screen sizes and different display devices.The display order of flexbox elements is independent of their order in the source code.

6.Flexbox properties:     
                                     1.align-content 
                                     2.align-items 
                                     3.align-self 
                                     4.flex 
                                      5.flex-basis 
                                      6.flex-direction                        
                                      7.flex-flow 
                                      8.flex-grow 
                                       9.flex-shrink. 
                                       10.flex-wrap. 
                                       11.justify-content

7.<body>:  The HTML <body> tag defines the main content of the HTML document or the section of the HTML document that will be directly visible on your web page.

8.Header Tags: The <header> element represents a container for introductory content or a set of navigational links. A <header> element typically contains: one or more heading elements (<h1> - <h6>).
            The <h1>, <h2>, <h3>, <h4>, <h5>, and <h6> elements are used to create headings in descending order of importance where <h1> is the most important and <h6> the least.

9.<p>: HTML paragraph tags are used to define the HTML paragraph element. The paragraph element begins with the HTML <p> tag and ends with the HTML </p> tag. The HTML paragraph element should not contain tables and other block elements.

10.<div>: The <div> tag is nothing more than a container unit that encapsulates other page elements and divides the HTML document into sections.




11.<img>: The HTML <img> tag is used to put an image in an HTML document.
           <img src=”images/dariyabi.jpg” alt=”dariya” height=”30” width=”30”>

12.<b>: <b> tag is used for specifying bold text. The intention with this tag is to markup text as bold without conveying any extra importance.

13.<a>: The <a> tag defines a hyperlink, which is used to link from one page to another. The most important attribute of the <a> element is the href attribute, which indicates the link's destination.

14.<br>: The <br> tag inserts a single line break. The <br> tag is an empty tag which means that it has no end tag.

15.<ol>: The <ol> tag (ordered list). An ordered list can be numerical or alphabetical. 
 
16.<li>: The <li> tag to define list items.

Progressive Web Applications:-
A progressive web application is built using modern web technologies but acts and feels like a mobile app.
 Introduced by Google engineer, in 2015 Alex Russell  and Frances Beriman coined the term Progressive Web Apps. 
Google is working on making sure that progressive web apps can really give users that native-app like experience. 
        1.The flow of a typical progressive web app goes thus: 

Starts out as accessible in tabs on the Web browser Shows the option of adding to the homescreen of the device. 
Progressively starts exhibiting app-like properties such as offline usage, push notifications and background sync

CLI -Command Line Interface :
   Command line interface is a user interface to a computer's operating system or an application in which the user responds to a visual prompt by typing in a command on a specified line, receives a response back from the system, and then enters another command.


COMMANDS:
Cat: cat command allows us to create single or multiple files, view contain of file, concatenate files and redirect output in terminal or files.
 The basic syntax of cat command is:      
                 $ cat filename
     
     2.  Cd: Cd takes a directory name as an argument, and switches into that                     
               Directory.
 The basic syntax of cd command is:
                    $cd Desktop
  
   3. Copy: copy one or more files and/or folders from one location to another location. 

The basic syntax of copy command is:
                      $copy file1 file2
       
      4. Mkdir: The mkdir command is is used to create new directories. A directory, referred       to as a folder in some operating systems, appears to the user as a container for other directories and files.
 The basic syntax of mkdir command is:
                   $mkdir name_of_directory
   
        5. Mv: moves one or more files or directories from one place to another.
The basic syntax of move command is:
                  $mv myfile mynew_filename
  
       6. Ls: lists all files and directories in the working directory.
The basic syntax of ls command is:
                    $ls
     
      7. echo: It is a command typically used in shell scripts and batch files to output status text to the screen or a file, or as a source part of a pipeline.
The basic syntax of echo command is:
           > echo Hello World
          Hello World
   
   8. ipconfig: Displays all current TCP/IP network configuration values and refreshes Dynamic Host Configuration Protocol (DHCP) and Domain Name System (DNS) settings.
The basic syntax of ipconfig command is:
            C:> prompt type ipconfig
      9. Rename: rename  files and in some implementations also directories.
The basic syntax of ren command is:
             $ren filename newname
     
    10. Nano:  nano is a command line text editor. It works just like a desktop text editor like TextEdit or Notepad, except that it is accessible from the the command line and only accepts keyboard input.
The basic syntax of nano command is:
          $nano hello.txt
  
     11. Rm: Delete one or more files or directories from a filesystem.
The basic syntax of rm command is:
            $del filename 


