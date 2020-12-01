# Week of November 30th
> **Stand-up:**
>1. Worked together on the SRS, SDD, and Test Plan
>2. Set up more meetings throughout the week (Tuesday and Thursday)

# Week of November 24th
1. Discussed 1 on 1 with Akkbas about the test cases for the UI and additional output data such as plots of the swarm location
2. So I created a new branch that handles output stuff. What I will need is the current drone's name and its position for every time it moves in the swarm. Its handled as a dictionary and that dictionary is converted to a dataframe. The dataframe is all set up, outputting the data to csv is done, and it plots.

# Week of November 16th
1. Worked on test cases for the UI
> **Stand-up:**
>> Discussed that we will need a meeting with Akkbas and what more needs to be done with the Swarm

# Week of November 9th
1. Communicated with parameter inputs, reviewed my warning messages code 
2. Added to the settings.json and User I/O for distribution size
3. Working with Will to get info, vehicle info, passed to the back-end for the swarm
> **Stand-up:**
>> Discussed what information needs to be passed between the front-end and back-end

# Week of November 2nd
1. Coded the warning messages for incorrect user input
2. Revised the test case pairing for the test document
> **Stand-up:**
>> Discussed what tasks we were going to do: Warning messages, UI terminal inputs, helping merge the code between the front-end with back-end, and maybe the log file

# Week of October 26th
1. Worked on the video for the demo
2. Worked on SRS and SDD (I fixed the event table, Use Case Diagram Sections, Fault Tolerance for Terminal Inputs for Quality Assurance, and User Requirements)
>**Code Progress**
>> Worked on python code to modify the settings.json, connected python plugin to unreal, and got Joe's image-processing link with my code for the terminal inputs 


# Week of October 20th
>**Stand-up**
>> 1. Discuss how we want to connect the front-end with the back-end
>> 2. What do we want for the Demo
>> 3. How we want to handle the UI

>**Code Progress**
>> 1. Worked on adding elements to the UI such as the slider for the drone distribution, log terminal, log button, and cleaned up the drop down buttons

>**Issues with UI**
>> 1. UI is not showing up when executed, Sam is currently helping me

>**Fixed UI Issues**
>> 1. Sam helped me: Connect the (Event Begin Play) to (Create UI widget, set the class of the UI Widget to UI) then split the variable of the return variable which creates (Set) then connect (Set) to (Add to ViewPort)

# Week of October 12th
1. I began to watch YouTube videos in the meantime to have a better understanding of the UI development; however, I still need to figure out what tasks I want to do without causing merge conflicts with Sam since she is also working on the UI. https://www.youtube.com/playlist?list=PLL0cLF8gjBprIHm0yo-Vj9oBwi2-gAIEd
> **Team Problems**
> > 1. Team is slow to make branches which is slowing down progress to begin working on code
> > 2. Currently we have one branch and its the master branch

>  **Stand-up: Team Problems Solved**
> > 1. Finally convinced the team to start making branches, now we are ready to code!
> > 2. Discussed weekly mergers, agreed for Tuesdays, _Will made a dev branch_

> **Code Progress**
> > 1. Modified the tasks: made UI interface an epic and began to create more detailed tasks such as the btns needed for input, save directory, and warning messages
> > 2. Made a _UI Input Parameter branch_


# Week of October 5th
> **Fixed - Build Issue from Week of Sept 28th** 
>>  Allowing .dylib, .obj, .lib into the repo and ignoring files such as .ini and .log Therefore, everyone's shared project now work

> **Importing World Problem**
> > The world map with the mountains is too large for GitHub and ignoring the files weren't working because those files were needed. 

> **Solution to the World Problem** 
> > I worked with Sam to have the map manually imported onto my local computer and be ignored for the repo. Therefore, if you want the map the developers will need to manually import it rather than pulling it in from GitHub.
 

# Week of September 28th
1. Had a meeting with Professor Akbas, discussed interface requirements more (would like to have plos/graphs of the data and have the user select the distribution of the drones)
2. Worked on the user-interface wire-frames (Section 3.1 and 3.2) on the SDD, and fixed formatting throughout the report
> **Problem - Build Issue on GitHub Repo**
> > Currently everyone's project is working independent but not working in the GitHub repository. As of now we have no solution other than it seems to be a compilation issue. _So far it works through Google Drive which means the problem is gitignore_


# Week of September 21th
1. Finished getting AirSim project into Unreal 4.24.3 and into the git repo
2. Begun working on SRS such as user interface requirements and user case models
3. Modified the Windows Build WIKI to include a link of the instructions from previous team in 2018

# Week of September 14th
1. Helping the team to install it on Windows, ensuring same version of Unreal
2. Created a wiki page for installing on Winwdows and this engineering notebook
3. Began to work on the SRS
4. Added gitignore to the GitHub repo to ignore unnecessary Unreal Engine files
5. Getting the Unreal Project into GitHub
6. Organized the homepage of the WIKI

# Week of September 7th
1. Created backlog, sprint board, and vision project with the team
2. Installed AirSim and Unreal on my computer, got it to work together

