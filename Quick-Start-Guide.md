## Prebuilt Packages
1. [mysmallbasic-1-0-3.zip](https://drive.google.com/file/d/1rVswHQ2N-7s6JdAZw-M5-M24DT0k8gs-/view?usp=sharing)
- Tested on Ubuntu linux and Windows
- Unzip it, and change directory to MySmallBasic
- run run.sh on Ubuntu linux and run.bat on Windows

2. [mysmallbasic-1-0-2.zip](https://drive.google.com/open?id=1499JN0-m83QveWYliEB0eXoplAGh9_SN)
- Tested on Windows
- Unzip it, change directory to MySmallBasic, and
- run run.bat on Windows

## Using Eclipse
- File -> Import -> Git (Project from Git) -> Clone URI with  (https://github.com/kwanghoon/MySmallBasic)
- Create a project by choosing "Import existing Eclipse projects"
- Press the mouse right button on src/com.coducation.smallbasic.gui/MySmallBasicGui.java -> Run As -> Java Application

## Using Shell
     1. Download the project

       git clone https://github.com/kwanghoon/MySmallBasic
       cd MySmallBasic/MySmallBasic

     2. Download JUnit library into ./lib/, for example, 

       wget -O ./lib/junit-4.12.jar http://search.maven.org/remotecontent?filepath=junit/junit/4.12/junit-4.12.jar
    
     3. Compile all Java files in the project into ./bin/

       find . -name "*.java" > sources.txt
       javac -d bin -cp "./lib/*" @sources.txt

     4. Run MySmallBasic GUI on Windows

       java -cp "./lib/*;./bin/" com.coducation.smallbasic.gui.MySmallBasicGUI

     4-1. You can run your SB programs directly without using GUI as

       java -cp "./lib/*;./bin/" com.coducation.smallbasic.MySmallBasicMain ./Samples/01_HelloWorld.sb 

     5. Or, Run it on Windows

       run.bat


## Caveat
- We intend MySmallBasic to be self-contained. It contains all external libraries such as jansi, jl, and so on. The only missing external library is for VLC that is required to make use of Video library in MySmallBasic. To use  Video library in your Smallbasic programs, you need to install VLC on your operating system first. 