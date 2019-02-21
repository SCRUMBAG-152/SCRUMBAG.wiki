<head>
<h1>ScrumBag</h1>
</head><br/><br/>

<b><h2>Navigation</b></h2><br/>
<ol type="1">
<li><a href="#Introduction">Introduction</a></li>
<li><a href="#Description"> Description </a></li>
<li><a href="#Requirements">Requirements</a></li>
<li><a href="#Overview"> Overview </a></li>
<li><a href="#Languages"> Languages </a></li>
<li><a href="#New">New Features</a></li>
<li><a href="#Schedule"> Schedule </a></li>

<li><a href="#Diagrams">Diagrams</a></li>
</ol>


<ol type="1">
<a id="Introduction"><h2><b><li>Introduction</li></b><br/></h2></a>
     
<h3>Purpose</h3>
<br>
             ScrumBag is a web-based application that allows teams to work together using the Scrum Management Technique 
             in a real-time environment. The objective of this application is to simplify the Scrum Management process by 
             incorporating unique user logins, drag-and-drop task cards, and the ability to view, but not modify, other 
             teams' current progress. This wiki will further detail how the application will be implemented and the 
             features that will be included. 
<br>
<h3>Scope</h3>
<br>
             The Scrum Management System is a model of the agile method that uses incremental development methods to break 
             smaller-scale projects into individual tasks that are assigned to users. As this is for project management 
             and therefore teams, the intended user is a company with smaller teams.
             <br>
             <br>
             Each user will have the ability to create projects and tasks and to access any other active projects.
<br>
          <h3>Overview</h3>
<br>
             The following sections will break down the aspects of the Scrum method and how this web application will 
             implement the method. 
<br>
<br>
<a href="#navigation">Back to Top</a>

<a id="Description"><h2><b><li>Description</li></b></h2></a>
<div>
<h3>Scrum Terminology</h3><br>
Scrum management has a flexible hierarchy that consists of Dreams, Novels, Epics, Stories, and Tasks using sprints.
<br>
      <div>
        <ul>
          <li><b>Sprints:</b></li>
			A time measurement (can be 2-3 weeks) where certain tasks are scheduled to be worked on. At the 
                        end of the sprint the team's project is reviewed for progress.
          <li><b>Dreams:</b></li> 
			The ultimate goal that you want to achieve but it is not well defined.
          <li><b>Novels:</b></li>
			A large project that is broken into multiple epics(chapters). Novels have a bit more direction 
                         than Dreams but they are still abstract.
          <li><b>Epics:</b></li>
			A large scale project that can be broken down further into stories. Epics begin the process of 
                        defining a basic outline and overall goal. 
          <li><b>Stories:</b></li>
			Also known as projects. Stories have main goal to achieve and when put together they fulfill their 
                        Epic parent. 
          <li><b>Tasks:</b></li>
			Small, assigned items that are organized into columns which identify the progress that they have 
                        made. Each task is assigned a point value which coordinates with how long the task should take to 
                        complete.
          <li><b>Project Board:</b></li>
			Each project will have a virtual board that includes columns where the tasks are placed. The 
                        columns available to users will be: Sprint Backlog, Doing, Done, and Information Locked.
                       <div>
                        <ul>
			    <li>Sprint Backlog:</li>
				The tasks that need to be completed in the current sprint. 
			   <li>Doing:</li>
				Tasks that have been assigned to a team/person that is in progress.
			   <li>Done:</li>
				Completed task.
			   <li>Information Locked:</li>
				When a task cannot be completed for some reason, the task is locked until the issue can be 
                                solved. 
                       </ul>
         </ul>
      </div>

</div>
<h3>Scrum Hierarchy</h3>
<img src="https://vectr.com/mnutter5/e10Axd5Z13.svg?width=628&height=342&select=eZNJFpyJL">


<br>
<a href="#navigation">Back to Top</a>

<a id="Requirements"><h2><b><li>Requirements</li></b></h2></a>
<div>
<details>
<summary>User Interface Requirements</summary>
    <p>
       <b>ID:UIR1</b>
       <br>
       <em>Main Window</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: After navigating to the URL the initial page is shown. </li>
           <li>Rationale: In order for the user to see the page.</li>
           <li>Dependency: None</li>
        </ul>
    </blockquote>
    <p>
       <b>ID:UIR2</b>
       <br>
       <em>Navigation Bar</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: At the top of the page, a navigation bar is shown that has the option to Login, Register, or go to the homepage. </li>
           <li>Rationale: In order for the user to navigate.</li>
           <li>Dependency: UIR1</li>
        </ul>
    </blockquote>
<p>
       <b>ID:UIR3</b>
       <br>
       <em>Home Page</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The user can navigate to the homepage where they can create a new project. </li>
           <li>Rationale: In order to create a new project.</li>
           <li>Dependency: UIR1, UIR2</li>
        </ul>
    </blockquote>
<p>
       <b>ID:UIR4</b>
       <br>
       <em>Register Page</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The user can register their account using their name, age, and email. </li>
           <li>Rationale: In order to create an account.</li>
           <li>Dependency: UIR1</li>
        </ul>
    </blockquote>
<p>
       <b>ID:UIR5</b>
       <br>
       <em>Login Page</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The user can log in using their name. </li>
           <li>Rationale: In order to log in to their account.</li>
           <li>Dependency: UIR1, UIR4</li>
        </ul>
    </blockquote>
    <p>
       <b>ID:UIR6</b>
       <br>
       <em>Create Project</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The ability for the user to create a project. Information that must be 
            provided is: project name, project description, total project points.</li>
           <li>Rationale: To create projects</li>
           <li>Dependency: UIR1, UIR5</li>
        </ul>
    </blockquote>
<p>
       <b>ID:UIR7</b>
       <br>
       <em>Existing Projects Page</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: Display of the current projects being worked on within the entire company.</li>
           <li>Rationale: In order for the user to see other projects or navigate to their own project.</li>
           <li>Dependency: UIR1, UIR5, UIR6</li>
        </ul>
    </blockquote>
<p>
       <b>ID:UIR8</b>
       <br>
       <em>Create Task Page</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: Create task card. Information required is: Task Description, Points Assigned, Person Assigned. 
              </li>
           <li>Rationale: Tasks are required to complete a project.</li>
           <li>Dependency: UIR1, UIR5, UIR6</li>
        </ul>
    </blockquote>
<p>
       <b>ID:UIR9</b>
       <br>
       <em>Scrum Dashboard</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The page will have all of a unique project's task cards and information. The dashboard will 
              contain the columns: Sprint Backlog, Doing, Done, and Information Locked
              </li>
           <li>Rationale: Tasks are organized within the Scrum board.</li>
           <li>Dependency: UIR1, UIR5, UIR6, UIR8</li>
        </ul>
    </blockquote>
      </details>        
</div>
<div>
<details>
<summary>Functional Requirements</summary>
    <p>
       <b>ID:FR1</b>
       <br>
       <em>Create User</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: Each new user has the ability to create a user. </li>
           <li>Rationale: In order for the user to register.</li>
           <li>Dependency: None</li>
        </ul>
    </blockquote>
    <p>
       <b>ID:FR2</b>
       <br>
       <em>User Registration</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: Users have the ability to register their account using their employee information. </li>
           <li>Rationale: In order for the user to register.</li>
           <li>Dependency: FR1</li>
        </ul>
    </blockquote>
<p>
       <b>ID:FR3</b>
       <br>
       <em>User Login</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The user can login to access information. </li>
           <li>Rationale: In order for the user to log in.</li>
           <li>Dependency: FR1, FR2</li>
        </ul>
    </blockquote>

      

   
<p>
       <b>ID:FR4</b>
       <br>
       <em>Assign a User to a Project/Story/Task</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The administrator has the ability to assign a user to a project/story/task 
              </li>
           <li>Rationale: To assign a user to a project/story/task</li>
           <li>Dependency: UIR1</li>
        </ul>
    </blockquote>
<p>
       <b>ID:FR5</b>
       <br>
       <em>Modify quadrants to the Scrum Dashboard</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The user has ability to add or remove quadrants to the Scrum dashboard. </li>
           <li>Rationale: To increase the amount of columns</li>
           <li>Dependency: None</li>
        </ul>
    </blockquote>
<p>
       <b>ID:FR6</b>
       <br>
       <em>Modify Quadrant Name</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The user has the ability to modify the header of a scrum dashboard quadrant. </li>
           <li>Rationale: To personalize the scrum dashboard.</li>
           <li>Dependency:</li>
        </ul>
    </blockquote>
    <p>
       <b>ID:FR7</b>
       <br>
       <em>Create Items</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: When logged in, all users have the ability to create projects, stories, and task lists to groups they are assigned to. </li>
           <li>Rationale: To create task, project, or story.</li>
           <li>Dependency: FR1, FR3</li>
        </ul>
    </blockquote>
<p>
       <b>ID:FR8</b>
       <br>
       <em>Modify Points</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: When logged in, the user has the ability to add or remove points from the projects, stories, and task lists they are assigned to. </li>
           <li>Rationale: In order for users/groups to be able to modify their tasks/projects.</li>
           <li>Dependency: FR1, FR3</li>
        </ul>
    </blockquote>
<p>
       <b>ID:FR9</b>
       <br>
       <em>Ability to modify task card position</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: The user, when logged in has the ability to change their assigned tasks to different quadrants on the scrum dashboard.
              </li>
           <li>Rationale: To organize the scrum dashboard</li>
           <li>Dependency: UIR1, UIR5</li>
        </ul>
    </blockquote>
<p>
       <b>ID:FR10</b>
       <br>
       <em>Guest Access</em>
    </p>
    <blockquote>
        <ul>
           <li>Description: Guests have the ability to see all existing projects, but do not have the ability to modify anything.
              </li>
           <li>Rationale: To have guests access the site.</li>
           <li>Dependency: </li>
        </ul>
    </blockquote>
  </details>            
</div>


<br>
<a href="#navigation">Back to Top</a>


<a id="Overview"><h2><b><li>Overview</li></b></h2></a>
<details>
<summary>General Overview</summary>
<div>
<ul>
<li>Login Page</li>
<ul>
<li>Create Login</li>
<li>Sign In</li>
</ul>
</ul>



<ul>
<li>Home Page</li>
<ul>
<li>Link - Projects</li>

<li>Link - Board</li>

</ul>
</ul>




<ul>
<li>Board Page</li>
<ul>
<li>Add/Remove Tasks</li>
<li>Add/Remove Users</li>
</ul>
</ul>


</div>
</details>

<br>
<a href="#navigation">Back to Top</a>



<a id="Languages"><h2><b><li>Tools/Libraries</li></h2></b></a>
<div>
<ol type="1">
<li>React</li>
<li>HTML 5</li>
<li>CSS</li>
<li>Express</li>
<li>Firebase</li>
<li>NodeJS</li>
</ol>
<br>







</div>

<br>
<a href="#navigation">Back to Top</a>





<a id="New"><h2><b><li>SP19 New Features</li></h2></b></a>
<div>

<br>


</div>

<br>
<a href="#navigation">Back to Top</a>

<h2><a id="Schedule"><li></a>
<b>Project Schedule</b></h2>
<details>
    <summary>Milestone 1:</summary>
    <p>
      <ul>
        <li>Wiki</li>
           <ul>
              <li>Marissa</li>
           </ul>
        <li>Login/Register Functionality</li>
           <ul>
              <li>Austin</li>
           </ul>
        <li>Fields for tables, task cards, projects, user profiles</li>
           <ul>
              <li>Kristen, Austin, Thien, Tyler, Marissa</li>
           </ul>
        <li>Working Site</li>
           <ul>
              <li>Kristen, Austin, Thien, Tyler, Marissa</li>
           </ul>
        <li>Functional Log In</li>
           <ul>
              <li>Austin</li>
           </ul>
        <li>Project and Board Page</li>
           <ul>
              <li>Kristen, Thien</li>
           </ul>
        <li>Web hosted through Netlify</li>
           <ul>
              <li>Tyler</li>
           </ul>
        <li>Database connection and design</li>
           <ul>
              <li>Tyler, Austin, Kristen, Marissa</li>
           </ul>
        <li>Scrumboard and Task Functionality</li>
           <ul>
              <li>Tyler, Thien, Marissa</li>
           </ul>
        <li>Project Board and Functionality</li>
           <ul>
              <li>Kristen, Thien</li>
           </ul>
        <li>React Framework</li>
           <ul>
              <li>Thien</li>
           </ul>
      </ul>
    </p>
</details>
<details>
    <summary>Milestone 2:</summary>

   <p>
      <ul>
        <li>Task Display Information</li>
           <ul>
              <li>Tyler</li>
           </ul>
        <li>Dashboard (To-do list, Notifications)</li>
           <ul>
              <li>Marissa, Austin</li>
           </ul>
        <li>Track: points, number of tasks, project stats</li>
           <ul>
              <li>Kristen, Tyler</li>
           </ul>
        <li>User Profiles</li>  
           <ul>
              <li>Austin, Thien</li>
           </ul>      
        <li>Sort and Search data</li>
           <ul>
              <li>Tyler, Kristen, Thien</li>
           </ul>
        <li>Board Themes(light, dark, rainbow)</li>
           <ul>
              <li>Thien, Marissa</li>
           </ul>
        <li>Drag and Drop</li>
           <ul>
              <li>Thien</li>
           </ul>
        <li>Multi-path updates</li>
           <ul>
              <li>Marissa, Austin, Thien, Tyler, Kristen</li>
           </ul>
        <li>Logout Functionality</li>
           <ul>
              <li>Austin</li>
           </ul>
      </ul>
   </p>
</details>

<p>
    Final Presentation:

   
      <ul>
        <li>Admin only/user privileges</li>
           <ul>
              <li>Austin, Tyler</li>
           </ul>
        <li>Project overview page</li>
           <ul>
              <li>Kristen</li>
           </ul>
        <li>Burndown Chart</li>
           <ul>
              <li>Tyler, Thien</li>
           </ul>
        <li>Dashboard display upcoming meetings</li>
           <ul>
              <li>Marissa, Thien</li>
           </ul>
        <li>Calendar functional</li>
           <ul>
              <li>Thien, Tyler, Austin</li>
           </ul>
        <li>Flag Tasks for assistance</li>
           <ul>
              <li>Tyler, Austin, Kristen</li>
           </ul>
        <li>Message Board/DM</li>
           <ul>
              <li>Kristen, Marissa</li>
           </ul>
        <li>Export Data</li>
           <ul>
              <li>Marissa, Tyler, Kristen</li>
           </ul>
        <li>Mobile Optimized</li>
           <ul>
              <li>Austin, Kristen, Marissa, Thien, Tyler</li>
           </ul>
      </ul>



</p>


|  Week          |  Mile 1-Mile 2 | 
| -------------- | --------------  | 
| Feb 17	 | **Milestone 1**     | 
| Feb 24	 | User Logout, Full Drag&Drop, Display Task Info, Testing |
| Mar 3		 | Connect user (Company, Projects, Tasks), Testing |
| Mar 10	 | User Profiles, Multipath Updates, Stat Tracking, Sort&Search, Testing |
| Mar 17	 | Admin/User Roles, Multipath, Stats, Sort&Search, Testing |
| Mar 24	 | User dashboard display, Calendar, Project Overview Page, Testing |
| Mar 31	 | Burndown Chart, Export data, Calendar, Testing |

<br>


|  Week          |  Mile 2-Finish | 
| -------------- | --------------  |
| Apr 7		 | **Milestone 2**  |	
| Apr 14	 | *Spring Break* Message Board, Flag tasks, Mobile, Testing |
| Apr 21	 | Mobile Optimization, Testing |
| Apr 28	 | **Presentations 4/30 & 5/2** |
| May 5		 | **Presentations end** |



<br>
<a href="#navigation">Back to Top</a>

<a id="Diagrams"><h2><b><li>Diagrams</li></b></h2></a>
<pre><b>Use Case Diagram</b></pre>
<img src= "https://media.discordapp.net/attachments/489227896909594628/519395268089741313/Scrum_Diagram.jpeg?width=549&height=518">
<pre><b>Wireframe</b></pre>
<img src="https://vectr.com/mnutter5/e10Axd5Z13.svg?width=640&height=640&select=c6bA26mF">
<pre><b>Class Diagram</b></pre>
<img src="https://cdn.discordapp.com/attachments/504410843773927464/511767007897845770/SCRUM_Project_Class_Diagram.png">
<pre><b>Sequence Diagram</b></pre>
<img src="https://media.discordapp.net/attachments/489227896909594628/519680276708982786/Scrum_sequence_1.jpeg?width=600&height=368">

<pre><b>Page References</b></pre>
<em>Add an employee</em>
<br>
<img src="https://cdn.vectr.com/kristenlabrie/aGx8wRgDC.png?maxwidth=400&maxheight=400&a22Pk8s77v">
<br>
<em>Start a new project</em>
<br>
<img src="https://cdn.vectr.com/kristenlabrie/a5yPDF0VG.png?maxwidth=400&maxheight=400&f66SnX87qA">
<br>
<em>Scrum Board</em>
<br>
<img src="https://vectr.com/mnutter5/e10Axd5Z13.svg?width=400&height=400&select=e10Axd5Z13page0">
<br>
<em>Existing projects page</em>
<br>
<img src="https://vectr.com/mnutter5/e10Axd5Z13.svg?width=400&height=400&select=aMq60F57">
<br>
<em>Login Page</em>
<br>
<img src="https://vectr.com/mnutter5/e10Axd5Z13.svg?width=500&height=450&select=b1loSjFq15">
<br>
</ol>

<pre><b>State at the end of FA18-150</b></pre>
<br>
<img src="https://cdn.discordapp.com/attachments/489227896909594628/516797301717598208/Current_State__Website.svg">
</p>

<br>
<a href="#navigation">Back to Top</a>