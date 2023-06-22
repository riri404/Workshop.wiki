1. Copy the MDK folder/directory to wherever you'd like your project to be  
<img src="https://github.com/en4395/Workshop_Images/blob/main/IntelliJ_Setup_1.PNG" width="550">  

2. Delete the 4 files with .txt extension  

<img src="https://github.com/en4395/Workshop_Images/blob/main/IntelliJ_Setup_2.PNG" width="550">  

3. Rename the project folder to the desired name of your mod  

<img src="https://github.com/en4395/Workshop_Images/blob/main/IntelliJ_Setup_3.PNG" width="200">  

4. Open IntelliJ
5. Select "Open", locate and select your mod folder
6. Choose "Trust Project"
7. Once the project is open and Terminal is done running, click File>Project Structure. In “Project Settings”, open the “Project” tab  
Select the appropriate SDK. In “Language level”, select “SDK default”. Click OK to close the “Project Structure” window  

<img src="https://github.com/en4395/Workshop_Images/blob/main/IntelliJ_Setup_4.PNG" width="550">
<img src="https://github.com/en4395/Workshop_Images/blob/main/IntelliJ_Setup_5.PNG" width="550"><br/><br/>  

8. Open the terminal tab  

<img src="https://github.com/en4395/Workshop_Images/blob/main/IntelliJ_Setup_6.PNG" width="550"><br/>  
9. In the command line, type `./gradlew genIntellijRuns` on MacOS and Linux, or just `gradlew genIntellijRuns` on Windows. Hit enter  

<img src="https://github.com/en4395/Workshop_Images/blob/main/IntelliJ_Setup_7.PNG" width="550"><br/>  
10. Wait for terminal to run and output in "BUILD SUCCESSFUL IN ...s"  

<img src="https://github.com/en4395/Workshop_Images/blob/main/IntelliJ_Setup_8.PNG" width="550"><br/>  

