Welcome to the biopatternsg wiki!.

Biopatternsg is system that built gene regulatory networks from a basic collection of biological objects and DNA data, gathering and processing PubMed abstracts, using Internet available informational resources like Mesh, GeneOntology, UniProt, PDB and others, and that uses logical engines, prolog and java code, to integrate and analyze them. To carry out the modeling of such networks, the scientific community uses and develops various computer services available through portals available on the Internet. Some of these portals are: GeneOntology, PDB, HGNC, Pathway Commons, UniProt, PubMed, among others. The mentioned sites provide services that make possible to access such services automatically and therefore, these can be used to organize knowledge bases that integrate their resources. Our team has developed a system that allows such integration and the analysis of the information obtained in different modalities. Services such as automatic identity modeling (e.g. receptor, enzyme, etc.), molecular functions, and biological processes for the objects in a network and their protein-protein interactions, have been implemented. Our work describe an ontological and logical alternative for the discovery of biological signaling pathways and regulatory subnetworks within an GRN. This document describe the system’s capabilities and modes of use, which we hope will facilitate the definition of adjustments and new requirements, aimed at improving the utility of the system we have called bioPatternsg (biopatterns searching). For this purpose, an example of modeling and analysis is used, in which it is desired to explore possible links between the regulatory processes inherent in SARS-COV and SARS-COV-2. For now, the example mentioned only illustrates the use of the system, so its results are for academic purposes only. This document includes an annex that allows observing the trace of the bioPatternsg execution and the knowledge bases it generates, as well as details regarding its downloading and installation.

**The different resources that will be mentioned in this wiki can be downloaded from**: [biopatternsg, data and modeling examples](https://github.com/biopatternsg/biopatternsg/tree/runnable). 

# **BioPatternsg: Installation, execution and tutorial**

BioPatternsg only is available on servers running Linux environments, by now. Java 8 or higher, and Prolog version 7.2.3, or higher, are required. You can access a server installation of the system using Windows' clients for ssh.

If you have access to our server then run the system and follow the [the researcher's guide](https://drive.google.com/file/d/1OlNQEu4D1BFIQ5gdv2SRAnZQlucjmN0V/view?usp=sharing) from section 2. We also recommend section 1 of the guide if you do not have a previous reference about the system works. The mentioned guide also includes the installation instructions described below. The Section 4 below describes how to run the system but prolog and java must be correctly installed first.

Steps for installing BioPatternsg:

1) Download the Prolog sources from https://www.swi-prolog.org/download/stable?show=all. We will use Prolog version 7.2.3. The installation from the sources allows the acces to scripts that verify the correct communication between Java and Prolog. We will assume that the Prolog installation is done in /usr /local /swi-prolog.

2) Install Java as a system utility. This implies that the java libraries are available in /usr/lib/jvm/. In this example we use Java 8.

3) The Prolog installation proceeds as follows.

> > * Unzip the Prolog sources in a folder of your choice. This step will generate the swipl-7.2.3 folder.

> > * Access the terminal in super user mode.

> > * Access swipl-7.2.3 and make a copy of the build.templ file, under the name build.sh.

> > * Edit the build.sh file, modifying the PREFIX variable in this way: PREFIX =/usr/local/swi-prolog. Save and close the file.

> > * Check the Prolog-linked dependencies, as the following link describes at: https://www.swi-prolog.org/build/Debian.html. For Prolog 7.2.3 that means to execute the following command. Note that we use  openjdk-8-jdk junit4 instead of default-jdk junit4.

> > > > \# apt-get install \\
> > > > build-essential cmake ninja-build pkg-config \\
> > > > ncurses-dev libreadline-dev libedit-dev \\
> > > > libgoogle-perftools-dev \\
> > > > libunwind-dev \\
> > > > libgmp-dev \\
> > > > libssl-dev \\
> > > > unixodbc-dev \\
> > > > zlib1g-dev libarchive-dev \\
> > > > libossp-uuid-dev \\
> > > > libxext-dev libice-dev libjpeg-dev libxinerama-dev libxft-dev \\
> > > > libxpm-dev libxt-dev \\
> > > > libdb-dev \\
> > > > libpcre3-dev \\
> > > > libyaml-dev \\
> > > > openjdk-8-jdk junit4

> > * Go to the /root directory and open the file located at ./.bashrc, adding the following lines:

> > > > export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:
> > > > /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/amd64:
> > > > /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/amd64/server/:
> > > > /usr/local/swi-prolog/lib/swipl-7.2.3/lib/x86_64-linux/

> > * Edit the line export  LD_LIBRARY_PATH so that it is on one line.

> > * Save the bashrc file and log out as super user. Reopen the terminal as super user and verify the environment variable LD_LIBRARY_PATH.

> > * Go to the swipl-7.2.3 folder and run the build.sh script. The Prolog installation will end after some minutes.

> > * Verify the following sentence “loading library (jpl) …… ..… ... ok” in the list of installed libraries.

> > * Log out as super user and open a terminal in user mode. Open the ./.bashrc in user mode and add the following lines:

> > > > export LD_PRELOAD=/usr/local/swi-prolog/lib/swipl-7.2.3/lib/x86_64-linux/libjpl.so
> > > > export PATH=$PATH:/usr/local/swi-prolog/bin
> > > > export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:
> > > > /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/amd64:
> > > > /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/amd64/server/:	
> > > > /usr/local/swi-prolog/lib/swipl-7.2.3/lib:
> > > > /usr/local/swi-prolog/lib/swipl-7.2.3/lib/x86_64-linux/

> > * Save the bashrc file, log out and reopen the terminal. Check the content of the environment variables.

> > * Run the following command:

> > * $ cd /usr/local/swi-prolog/lib/swipl-7.2.3/doc/packages/examples/jpl/java/Test

> > * Run the following command to verify the correct communication between Prolog and Java.

> > * $ cd ./run.sh

> > * The output to the command should be (repeat the command if some test fails):

> > > > JPL demo: Test
> > > > test 0...passed
> > > > test 1...passed
> > > > test 2...passed
> > > > test 3...passed
> > > > test 4...passed
> > > > test 5...passed
> > > > test 6...passed
> > > > test 7...passed
> > > > test 8...passed
> > > > test 9...passed
> > > > test 10...passed
> > > > test 11...passed
> > > > test 101...130000013010313031...7474676767687588889898989899898989898898989898999999passed

4) Download, unzip and run bioPatternsg. [To download the systems'](https://github.com/biopatternsg/biopatternsg/tree/runnable) zip file of the system use the CODE icon.
It is recommended to run the system on a server, since the modeling processes usually require important computational time and resources. The system runs on a personal computer but we recommend at least 4-8 GB of RAM and recent generation processors.

> > * Unzip the system using the following command:

> > * $ unzip bioPatternsg.zip

> > * Go to the bioPatternsg folder. The folder must contain the following elements:

> > > > > bioPatternsg.jar   % The system.

> > > > > data		   % Folder containing the data required for the different experiments related to each GRN.

> > > > > language	   % Texts messages used in the system menus in different languages.	

> > > > > lib		   % Libraries supporting the system.

> > > > > minery		   % It will contain the models for each GRN and the models integration for each one of these.

> > > > > README.TXT         % Includes this installation guide.

> > > > > bioinformant_summarizer	% Summarizing system that allows the processing of abstracts.

> > > > > scripts		        % scripts for the development of queries and regulatory pathways searches

> > * Run the following command and choose a language.

> > * $ java -jar bioPatternsg

> > *  Proceed as described in the section 2 of [the researcher's guide](https://drive.google.com/file/d/1OlNQEu4D1BFIQ5gdv2SRAnZQlucjmN0V/view?usp=sharin).  It is recommended to follow the trace described in the Annex A of the same guide.












	







