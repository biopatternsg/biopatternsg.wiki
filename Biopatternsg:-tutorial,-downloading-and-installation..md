Welcome to the biopatternsg wiki!

# **Biopatternsg: Installation, execution and tutorial**

Biopatterns runs on Linux environments so far, but once installed on a server, it can also be accessed from Windows. The installation that we explains here runs on a machine with Linux Debian 12, Python 3.11.2, Java 17, and Prolog version 9.0.4.

If you have access to a server running biopatternsg, use the following programs to get access and run modelling processes:

1) Open up a secure shell terminal using the ssh command using a Linux terminal or the Window's powershell or cmd commands.

If you are a Windows user install:

2) [Filezilla](https://filezilla-project.org/download.php?type=client), to access the server in the explorer mode. Useful to explore your data in the server.

if you are a user with an account on a server, go directly to the section 8 of this guide.


========================================================


For developers:
At the end of this guide an example using NetBeans will show you how to get access to the code and run the system; please before that, follow the instructions below, to be sure that everything is well configured and working.



========================================================

1. Java installation:

========================================================

Get access as root or use the sudo command, and run the following commands:

$ sudo apt update

$ sudo apt install default-jdk

Once the installation has finished, check your java version:

$ java -version

Output:
openjdk version "17.0.13" 2024-10-15
OpenJDK Runtime Environment (build 17.0.13+11-Debian-2deb12u1)
OpenJDK 64-Bit Server VM (build 17.0.13+11-Debian-2deb12u1, mixed mode, sharing)




========================================================

2. Prolog and JPL:

========================================================

Get access as root or use the sudo command, and run the following commands:

$ sudo apt-get update

$ sudo apt -y upgrade

$ sudo apt-get install swi-prolog

$ sudo apt-get install swi-prolog-java



========================================================

3) Installing Python packages, wget, git and the screen command:

========================================================

Run the following command to install the screen application (useful to track the modeling processes)

$ sudo apt install screen

The following packages ensure a robust environment for python for software development.

$ sudo apt install build-essential libssl-dev libffi-dev python3-dev

In case you do not have git installed.

$ sudo apt install git

In case you do not have wget installed.

$ sudo apt install wget



========================================================

4. Setting the bashrc file:

========================================================

Check where java and prolog are located, and set JAVA_HOME and SWI_PROLOG_HOME as we show below.

Edit the your ./.bashrc file, to include the following lines (be sure that each export line occupies only one line):

export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64

export SWI_PROLOG_HOME=/usr/lib/swi-prolog

export LD_PRELOAD=$SWI_PROLOG_HOME/lib/x86_64-linux/libjpl.so:$JAVA_HOME/lib/server/libjvm.so

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$JAVA_HOME/lib/:$JAVA_HOME/lib/server/:$SWI_PROLOG_HOME/lib/:$SWI_PROLOG_HOME/lib/x86_64-linux/

Update the shell.

$ source ~/.bashrc



========================================================

5) Installing miniconda:

========================================================

Here we use miniconda to manage python virtual environments; please proceed as follows.

$ mkdir -p ~/miniconda

$ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda/miniconda.sh

$ bash ~/miniconda/miniconda.sh -b -u -p ~/miniconda

$ rm ~/miniconda/miniconda.sh


========================================================

6) Getting biopatternsg from GitHub:

========================================================

Because a modeling process usually requires time and computational resources, we recommend running the system on a server. The system can be run on a personal computer, but we recommend one with at least 8GB of RAM and multicore processors.

Make a directory named biopatternsg:

$ mkdir -p ~/tools/biopatternsg

Change to the biopatternsg directory:

$ cd ~/tools/biopatternsg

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

 > biop.sh  % shell script to execute the system.

 > data   % Folder containing the data required for the different experiments related to each GRN.

 > doc    % % Folder containing the guide for the use of the system.

 > language   % Texts messages used in the system's menus in different languages.

 > lib   % Libraries supporting the system.

 > minery   % It will contain the models for each GRN and its models.

 > README.TXT

 > scripts        % Python and Prolog scripts for the KB's construction, execution queries and the regulatory pathways searches.


========================================================

7) Creating a python virtual environment:

========================================================


Activate the miniconda's base python virtual environment.

$ source ~/miniconda/bin/activate

Create the biopatternsg python virtual environment.

(base) $ conda create -n biopatternsg python=3.12

(base) $ conda activate biopatternsg

Install the following python packages: nltk, regex and tqdm

(biopatternsg) $ pip3 install nltk regex tqdm

(biopatternsg) $ conda deactivate

(base) $ conda deactivate


At this point you are ready to run and track a modelling process... 


========================================================

8) Running a modeling process:

========================================================

Biopatternsg includes two folders ("data" and "minery"),  to illustrate the modeling process and the kind of results
that they produce. Going to the data folder we will see a folder named COVID_19, which contains different data settings for different modeling process for COVID-19; let's say we shoose  COVID-19-IMMUNOLOGY from them. Below are the files that we will see in the data/COVID-19/COVID-19-IMMUNOLOGY folder; it is important to know about them before we start a modeling process.

a) SARS-COV-2-Regulatory. Normally the file related to this option contains the regulatory DNA sequence of a gene and it is used by the system to explore transcription factors for it. In this example we are modelling a GRN for a disease and transcription factors are not used but normally, when you are modeling a GRN for a gene, they are.

b) expert_objects.txt. This file lists the initial set of objects for the network to model.

c) homologous (optional). This file lists the names of homologous proteins related to a protein or some proteins of interest. In this experiment the file is empty.

d) pubmed_IDsExp (optional). It corresponds to a list of PubMed IDs of abstracts that the user/expert wants to be included in the network’s modeling.


Now let's run a modelling process:

Activate an screen session to track your experiment.

$ screen

Change to the biopatternsg's folder:

$ cd ~/tools/biopatternsg

Run the biopatternsg system using the following command and then choose a language:

(biopatternsg) $ ./biop.sh

Choose COVID-19 from the network's list of GRNs available.

Choose COVID-19-IMMUNOLOGY from the modeling processes' list available.

Set the following parameters to star a modeling process:

Regulatory region file name: SARS-COV-2-Regulatory

(Please, set the name of the file with the regulatory region of an object
of your interest. Be sure to provide the name correctly with its extension if the file has one).

Select search source for Transcription Factors:
1. TFBind
2. Jaspar
3. TFBind/Jaspar

1

(Here we set the service to search for TFs for the DNA sequence provided above.
For the options 2 and 3 above please go to [genome.ucsc.edu](https://genome.ucsc.edu/) and follow [this short video tutorial](https://drive.google.com/file/d/1YrpvG-NLLg1wAwLDQwpCKVunOi38_FiV/view)).

Confidence value for TFs search (0-100): 98

(This parameter sets that level of confidence we want for the FTs proposed from TFBind and Jaspar)

Number of PDB objects (The amount of PDB objects that must be downloaded): 0

(This means that for the moment we are not interested in objects from PDB.
See the [the researcher's guide](https://drive.google.com/file/d/1wUMuPg_Eu7RbxsfzKsymx7kKyxYgOMyu/view?usp=drive_link) for details)).

Number of searching levels (Number of levels to build the network): 0

(This sets the number of iterations on PDB searching for new objects for the network.
Given that we set zero in the last parameter then this parameter must be zero too).

Do you want to specify your own set of PubMed IDs? ..(Y/N): n

(if you select yes in this parameter please provide the name of the file with the PubMed IDs)

Number of PubMed IDs for every pair of combined symbols: 10

(Here we set how many abstracts must be downloaded from PubMed
for each one of the possible interactions in our network. The number
provided (ten in this example) can be any; the larger the number the bigger the
knowledge base of interactions and its documentation).


Only short names to combine and generate paired symbols... (Y/N): y

(This parameter sets if we want to only use the short names of our biological objects or not.
If the option selected is yes then the modeling process is faster but less precise about the interactions.
This option yes is useful when we are doing the first exploring experiments).

Once we have finished the parameterization of our experiment the
the modeling process will start, and we will see something like this:

**Searching complementary information for the objects indicated by the expert..
 
search JAK.......

search JAK3......
......
......


At his point you can leave the modeling process running as it will spend some time before ending. 
To leave your modeling process running, use the Ctrl + a + d keys. You can leave the server at that moment and later recover your session using screen -r. Once your session has finished you can end the tracking of your terminal using Ctrl + d.

For details about the system and the way it works, please go to [the researcher's guide](https://drive.google.com/file/d/1wUMuPg_Eu7RbxsfzKsymx7kKyxYgOMyu/view?usp=sharing).


**In case you have problems when you are running jpl in an experiment:**

Your system's jpl.jar version probably will be newer than the version stored in the lib folder of the biopatternsg project. In case you have a problem with the jpl.jar versions, please copy your system's version to the lib project's folder, in order to change the biopatternsg jpl.jar. If the problem persist we recommend to install prolog manually using the steps described in: https://www.swi-prolog.org/build/unix.html. We recommend to use the github option. Be sure that the jpl tests are fine when you run the prolog's installation tests. Once the installation have finished copy the system's jpl.jar version to the projet's lib folder.



========================================================

9) Running the system (using NetBeans):

========================================================

Please, follow the instructions given above. They will ensure you that your machine is well configured to run the code in your framework; besides offering you the data and minery folders, required later to run the system properly using NetBeans.

Now, proceed to define your local version of the biopatternsg' system sources:

Make a directory named biopatternsg-nb:

$ mkdir biopatternsg-nb

Change to the biopatternsg directory:

$ cd biopatternsg-nb

Run the following commands:

$ git init

$ git remote add origin https://github.com/biopatternsg/biopatternsg.git

$ git pull origin master

please, copy the local folders data and minery, from the biopatternsg folder, to the biopatternsg-nb folder. This will offer to you the data and the minery examples needed to run the system properly.

Activate the biopatternsg's python virtual enviroment as we describe in 3.

Open up netbeans:

(bippatternsg) $ netbeans &

and then, the biopatternsg project.

If some jar files seems to be lost, please add them. Usually the jpl.jar and GSON.jar could require this step. You will locate those jars in the lib folder of the project.

The main class of the system is pipeline.BioPattern. Go to the Properties of the project, select the Run tab, and make sure that the mentioned class is declared as the main one.

In the Properties>Run tab, section VM options, set up the following line:

-Djava.library.path="/usr/lib/swi-prolog/lib/x86_64-linux/"

Run the system, you should see the following initial menu:

BioPatternsg

1.- ENGLISH

2.- ESPAÑOL

Proceed as described in section 8. To go deep in the use of the bipatternsg system you can go to [the researcher's guide](https://drive.google.com/file/d/1wUMuPg_Eu7RbxsfzKsymx7kKyxYgOMyu/view?usp=drive_link). 