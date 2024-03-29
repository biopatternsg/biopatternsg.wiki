Welcome to the biopatternsg wiki!

# **Biopatternsg: Installation, execution and tutorial**

Biopatterns runs on Linux environments so far, but once installed on a server, it can also be accessed from Windows. The installation described here was performed on a machine running Debian 10. Java 8 or higher, and Prolog version 7.2.3 or higher are required. Here we describe the installation of prolog using apt, which implies the version 8.0.2. About Java, OpenJDK 11 has been used, which is the version that Debian 10 includes by default. If you are a Windows user, the following programs are recommended to access a server: 1) [PuTTY](https://www.putty.org/), to access the server in terminal mode and 2 ) [WinSCP](https://winscp.net/), to access the server in files explorer mode. Terminal mode is used in this guide. The explorer mode will allow you (from Windows) to access the different folders on the server in graphic mode.

If you have access to our server then run the system and follow the [the researcher's guide](https://drive.google.com/file/d/1gL2lu4MwYnfMy7ClYKpeBvKR-BN0og96/view?usp=sharing). The Section 3 and 4 below, describes how to run the system but prolog and java must be correctly installed first. Use section 3 of this wiki from the line "--> List the contents of the ..." to know how to track your experiments using the screen command.

If you are a developer, please follow the instructions at the end of this page. An example using NetBeans will show you how to get access to the code and run the system. We recommend to follow the instructions 1, 2, and 3, to be sure that everything is well configured.

Steps for installing Biopatternsg:

1. Java installation.

Get access as root or use the sudo command, and run the following commands:

$ sudo apt update

$ sudo apt install default-jdk

Once the installation has finished, check your java version:

$ java -version

Output:
openjdk version "11.0.9" 2020-10-20
OpenJDK Runtime Environment (build 11.0.9+11-post-Debian-1deb10u1)
OpenJDK 64-Bit Server VM (build 11.0.9+11-post-Debian-1deb10u1, mixed mode, sharin

2. Prolog and JPL installation:

Get access as root or use the sudo command, and run the following commands:

$ sudo apt-get update

$ sudo apt-get install swi-prolog

$ sudo apt-get install swi-prolog-java

Edit the your ./.bashrc file, including the following lines (be sure that each export occupies only one line):

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/jvm/java-11-openjdk-amd64/lib/:/usr/lib/jvm/java-11-openjdk-amd64/lib/server/:/usr/lib/swi-prolog/lib/:/usr/lib/swi-prolog/lib/x86_64-linux/

export LD_PRELOAD=/usr/lib/swi-prolog/lib/x86_64-linux/libjpl.so

3) Installing biopatternsg (git option):
Since the modeling processes often require time and computational resources, it is recommended to run the system on a server. The system can be run on a personal computer, but it must be a well-resourced one. Machines with at least 8GB of RAM and latest generation processors are recommended.

Make a directory named biopatternsg:

$ mkdir biopatternsg

Change to the biopatternsg directory:

$ cd biopatternsg

Run the following commands:

$ git init

$ git remote add origin https://github.com/biopatternsg/biopatternsg.git

$ git fetch origin runnable

$ git checkout runnable

Output:
Branch 'runnable' set up to track remote branch 'runnable' from 'origin'.
Switched to a new branch 'runnable'

The output above means that you are already synchronized with the runnable version of the system.

--> List the contents of the biopatternsg folder:

$ ls -l

It must shows something like: 

 > biopatternsg.jar   % The system.

 > data		   % Folder containing the data required for the different experiments related to each GRN.

 > language	   % Texts messages used in the system's menus in different languages.	

 > lib		   % Libraries supporting the system.

 > minery	   % It will contain the models for each GRN and the models' integration for each one of these.

 > README.TXT         % Includes this installation guide.

 > bioinformant_summarizer	% The Summarizer system that allows the processing of abstracts.

 > scripts		        % Scripts for the development of queries and the regulatory pathways searches.

Run the following command to track the terminal in which the system will run.

$ screen

Run the system using the following command; then choose a language.

$ java -jar biopatternsg.jar



Proceed as described in [the researcher's guide](https://drive.google.com/file/d/1gL2lu4MwYnfMy7ClYKpeBvKR-BN0og96/view?usp=sharing).

Once your session has finished you can end the tracking of your terminal using Ctrl + d. If you want to leave your experiment running, then use the Ctrl + a + d keys. You can leave the server at that moment and later recover your session using screen -r.

**In case you have problems running jpl:**

Your system's jpl.jar version probably will be newer than the version stored in the lib folder of the biopatternsg project. In case you have a problem with the jpl.jar versions, please copy your system's version to the lib project's folder, in order to change the biopatternsg jpl.jar. If the problem persist we recommend to install prolog manually using the steps described in: https://www.swi-prolog.org/build/unix.html. We recommend to use the github option. Be sure that the jpl tests are fine when you run the prolog's installation tests. Once the installation have finished copy the system's jpl.jar version to the projet's lib folder.

In you have install prolog manually then the lines to add to the .bashrc file are slightly different. Let's say you have installed prolog at the folder SWI_PROLOG_PATH=/usr/local/swi-prolog/. Here the lines:

export LD_PRELOAD=$SWI_PROLG_PATH/lib/swipl/lib/x86_64-linux/libjpl.so

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/jvm/java-11-openjdk-amd64/lib/:/usr/lib/jvm/java-11-openjdk-amd64/lib/server/:/usr/lib/jvm/java-11-openjdk-amd64/include:/usr/lib/jvm/java-11-openjdk-amd64/include/linux:$SWI_PROLOG_PATH/lib/swipl/lib:$SWI_PROLOG_PATH/lib/swipl/lib/x86_64-linux

**-------------------------------**


4) Installing biopatternsg (zip option):

To install biopatterns, you only need to download it, unzip it and run it. Get access [to download the systems'](https://github.com/biopatternsg/biopatternsg/tree/runnable) zip file and use the CODE icon. Since modeling processes often require time and computational resources, it is recommended to run the system on a server. The system can be run on a personal computer, but it must be a well-resourced one. Machines with at least 8GB of RAM and latest generation processors are recommended.

Unzip the system using the following command:

$ unzip biopatternsg-runnable.zip

Go to the biopatternsg-runnable folder and list its contents using the following command:

$ ls -l

The mentioned folder should contain the following items:

 > biopatternsg.jar   % The system.

 > data		   % Folder containing the data required for the different experiments related to each GRN.

 > language	   % Texts messages used in the system menus in different languages.	

 > lib		   % Libraries supporting the system.

 > minery		   % It will contain the models for each GRN and the models integration for each one of these.

 > README.TXT         % Includes this installation guide.

 > bioinformant_summarizer	% Summarizing system that allows the processing of abstracts.

 > scripts		        % scripts for the development of queries and regulatory pathways searches

Run the following command to track the terminal in which the system will run.

$ screen

Run the system using the following command; then choose a language.
$ java -jar biopatternsg.jar

Proceed as described in [the researcher's guide](https://drive.google.com/file/d/1gL2lu4MwYnfMy7ClYKpeBvKR-BN0og96/view?usp=sharing). 

Once your session has finished you can end the tracking of your terminal using Ctrl + d. If you want to leave your experiment running, then use the Ctrl + a + d keys. You can leave the server at that moment and later recover your session using screen -r.

**In case you have problems running jpl:**

Your system's jpl.jar version probably will be newer than the version stored in the lib folder of the biopatternsg project. In case you have a problem with the jpl.jar versions, please copy your system's version to the lib project's folder, in order to change the biopatternsg jpl.jar. If the problem persist we recommend to install prolog manually using the steps described in: https://www.swi-prolog.org/build/unix.html. We recommend to use the github option. Be sure that the jpl tests are fine when you run the prolog's installation tests. Once the installation have finished copy the system's jpl.jar version to the projet's lib folder.

In you have install prolog manually then the lines to add to the .bashrc file are slightly different. Let's say you have installed prolog at the folder SWI_PROLOG_PATH=/usr/local/swi-prolog/. Here the lines:

export LD_PRELOAD=$SWI_PROLG_PATH/lib/swipl/lib/x86_64-linux/libjpl.so

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/jvm/java-11-openjdk-amd64/lib/:/usr/lib/jvm/java-11-openjdk-amd64/lib/server/:/usr/lib/jvm/java-11-openjdk-amd64/include:/usr/lib/jvm/java-11-openjdk-amd64/include/linux:$SWI_PROLOG_PATH/lib/swipl/lib:$SWI_PROLOG_PATH/lib/swipl/lib/x86_64-linux

**-------------------------------**

5) Running the system (using NetBeans).

Follow the instructions 1, 2 and 3. They will ensure you that your machine is well configured to run the code in your framework; besides offering you the data and minery folders, required later to run the system properly using NetBeans.

Now, proceed to define your local version of the system's sources:

Make a directory named biopatternsg:

$ mkdir biopatternsg

Change to the biopatternsg directory:

$ cd biopatternsg

Run the following commands:

$ git init

$ git remote add origin https://github.com/biopatternsg/biopatternsg.git

$ git pull origin master

please, copy the local folders data and minery, from the local runnable branch, to the local master branch. This will offer you the data and the minery examples needed to run the system properly (see step 3).

Open up the project.

If some jar files seems to be lost, please add them. Usually the jpl.jar and GSON.jar could require this step. You will locate those jars in the lib folder of the project.

The main class of the system is pipeline.BioPattern. Go to the Properties of the project, select the Run tab, and make sure that the mentioned class is declared as the main one.

In the Properties>Run tab, section VM options, set up the following line:

-Djava.library.path="/usr/lib/swi-prolog/lib/x86_64-linux/"

Run the system, you should see the following initial menu:

BioPatternsg

1.- ENGLISH
2.- ESPAÑOL

Proceed as described in [the researcher's guide](https://drive.google.com/file/d/1OlNQEu4D1BFIQ5gdv2SRAnZQlucjmN0V/view?usp=sharin). 