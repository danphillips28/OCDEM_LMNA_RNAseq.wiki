*This webpage is called a Wiki. It is a prominent feature of this website we are using, called gitHub. gitHub is a real hub for computational people and their programming activities. It allows you to host your programmes and the code that creates them as well as to interact with the people using 
them to help users resolve issues. The Wiki pages can act as detailed documentation for a given project and in this case also a tutorial. By following along, you can learn about how to analyse the RNA-sequencing data from this experiment and do it yourself. There will be lots of code provided (obviously), but please try to refrain from simply copying and pasting it into the command-line. The small change of writing it out yourself line-by-line will help you to think about what you are doing and why and will honestly make a big difference in how well you learn to analyse data like this in the future. With that said, let's dig in!

***

# Steps of this Pipeline:
When analysing RNA-sequencing data, often, but definitely for our purposes, the process can be split into two phases, each (usually) in different "places" and with various sub-steps.

## Processing of _Heavy_ Sequencing Data Using High Performance Computing (HPC) Nodes (i.e. "Supercomputer")
* A. Downloading the Data
* B. Checking Data Integrity 
* C. Checking Raw Data Quality
* D. Adapter Trimming and Quality Processing
* E. Checking Trimmed Data Quality
* F. Quantification of Transcript Isoform Expression

## Statistical Analysis of _Light_ Expression Data to Answer Specific Biological Questions (e.g. in RStudio)
1. Importing Expression Data
2. Data Wrangling, Filtering and Normalisation
3. Exploring Sources of Variance
4. Statistical Modelling
5. Exploration of Results


***

# Accessing ARC
Before we get started, here's a reminder of how to access one of the Oxford University HPCs, called ARC [Advanced Research Computing]. After installing and running MobaxTerm, you need to type the following into the command line:

```{bash}
ssh <username>@arc-login.arc.ox.ac.uk
```

Note that \<this\> is a standard convention in programming, where you are to substitute your own input. You are then required to enter your password. Note, you are now using a UNIX system (Linux operating system), where it is standard that your password does not actually show up as you type it. Go in blind. When you reach the other side, you will be in your "home" directory on the login node. This is a little space just for you in a little village of similar spaces for other users of the HPC. _Emphasis on **small!**_ This location is not appropriate for storing large data and definitely not for carrying out bulky analyses. In fact, not only can you get us (namely Fredrik!) in trouble for doing so, you can actually slow down or even break the HPC for everybody else using it... What you need to do is go to a space specifically designed for such things. Think of it as stepping out of a little cupboard through a similarly small door into a gigantic hall, where you can run around and play (almost) as much as you want. The following command is that door, and the $DATA directory is the gigantic hall. 

```{bash}
cd $DATA
```

You will now be in the hall and nearly ready to do some work. A few things first. "cd" is a command which means "change directory". A directory, if it wasn't obvious, is a place. You are always in a place on a UNIX system, and it's really important to remember where you are, because programming involves a lot a lot a lot of walking back and forth through doors like we just did. It's very easy to get lost. Another thing. As well as places there are "levels", just like on your normal PC. You can enter a folder ("directory", hereafter), and go "down" a level into a sub-directory, and down once again into a sub-sub-folder, etc. Of course, what's a directory or sub-directory or sub-sub directory is all _relative_. You can follow relative paths using . and .. commands. Here, . means "where I am now" and .. means "the directory above where I am now". Perhaps a little weird perhaps a little basic, but these (along with cd) will be the commands you use probably more than any other. So it's worth explaining them. After cd and your . and .. commands, your next most commonly used command will be "ls", which means "list", and will show you all the stuff in the directory you're inside. Again, you need to rely on these because unlike your PC, there's no pictures of files and folders. Only a black screen and your code. Also note that you don't always need to type everything out fully. You can start writing a e.g. file name, but at some point click the "tab" key. This will show you, given what has been typed, the possible options for how to finish it. If there is only a single ending given what is typed, it will fill it in for you. This is very helpful as it means you can be sure you have not introduced a spelling mistake when writing things out. Ok, moving on. When you change directory into $DATA you're in the big hall, but this is communal, and not where we are supposed to work. We have another big space specifically for your project. If you use your ls command you will see all the other spaces for other projects which, if you try to go in to, you will be blocked from doing so. To get into our space you enter the following command;

```{bash}
cd /data/ocdm-lmnamut-rnasec/
```

If you look at what's in here (with ls), you'll see there's three directories. ocdm0351 is a space just for me. You will have your own "private" space. And LMNA_RNAseq_Analysis is a space I've made for us both. The reason is so that if I need to I can get involved in what you're doing, e.g. if you have issues. I made this directory myself. You can make directories using the mkdir ("make directory") command. One more thing to note about this before we get going. Now you're a programmer, _no more spaces_. Spaces in directory names and files names will cause you a huge headache. A common practice is to use underscores instead, or full-stops, or hyphens. It depends a little on the context. Underscores or just spaceless words are safest. If you change into the LMNA_RNAseq_Analysis directory you can start analysing your data. 

# A. Downloading the Data
OK I lied. You're not working quite yet. For this step you can just read what I did, which is download the data. So usually this is pretty simple. You could do the following bit of code:

```{bash}
wget <URL_of_location_where_the_data_is_eg_sequencing_company_online_portal>
```

wget is a super handy linux function which essentially allows you to download something from the internet. One thing to note is that as a standard the thing being "wgot" will land in . and so it's important to _be_ where you want it to land before submitting the code, else it'll land somewhere random and this could be a problem if it's e.g. a terabyte of sequencing data. For instance, it might land in your home directory, and then we are in trouble. So I did this bit for us (a typically anxiety-inducing step in most pipelines). 

Here is how I did it. I started an "interactive" job on the HPC. You can think of this as stepping into a parallel realm, one that looks just like the one we were just in (i.e. /data/ocdm-lmnamut-rnasec/), but now we have super-powered computer-cleverness at our disposal. If you didn't do this, you would have the computer processing capabilities of basically a normal PC, and we would still be in the "normal" realm. Confusingly, even in our own little project space, we still share the same environment as everyone else. So if we start doing lots of work in there requiring lots of computational power, it clutters it up for everyone else. **This will get us in big trouble.** So, if you're going to do something other than making and changing directories and other little processes, you need to run an interactive job and enter the supercomputing realm, or write a job submission script to post to the supercomputer. We will get to that below, and it is how we will do most of the analysis. Anyway, here's how I downloaded the data (note that code is read line-by-line, and a # stops anything that follows from being run, and is therefore often used for annotating and adding comments, like below). 

```{bash}
ssh-keyscan gweusftp.azenta.com >> ~/.ssh/known_hosts # scan for their access key and add it to our known_hosts
salloc --nodes=4 --ntasks-per-node=16 --mem-per-cpu=16G --time=24:00:00
srun -p interactive pty /bin/bash # launch an interactive job
sftp keanu_paphiti_st-hughs_ox@gweusftp.azenta.com # log into the azenta portal with your details
<enter_your_password>
lcd /data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis # set where we want the download to land
get -r 40-929827723/ # recursively download everything inside the 40-929827723/ directory
```

So that actually took way longer than expected. I had to add a whole bunch more computational power to get them (on the second line - more on that later). But now we (hopefully) have the data. The data is raw next-generation sequencing (NGS) files (fastq format) and some text information stuff. But is it damaged? Transferring data often comes with unexpected consequences (like that scene in Willy Wonka where Mike Teevee demands Wonka use WonkaVision to teleport him into the TV but he ends up really small). So now comes your first and very important task. 

# B. Checking Data Integrity 
  
Now I think of it the WonkaVision analogy is really good. Because sometimes what happens during a remote download is that your files are smaller than they should be. That's the first thing you can do. Is to simply eyeball or otherwise check that the files are the size they were before you downloaded them. But luckily there's a much more rigorous and speedy way to check data integrity programmatically: using md5sum keys. The logic is like this. Every file (imagine a sequencing file of 1 million lines, each with 250 character strings of AGTCs i.e. reads) has a unique fingerprint. Before the download the perfectly legit file(s) will have such a fingerprint. If any change at all has occurred during the download, even a single A changing to a G, or something more drastic like the whole thing becoming corrupted nonsense, this fingerprint will be different. These fingerprints are md5sum scores. You can generate an md5sum score for a file by the following.

```{bash}
md5sum <yourfile>
```

This would output a long complex code to the screen. And this is what the sequencing company did before they sent the files, and they sent them along with all these codes (although usually they come altogether in a single text file). Handily, we can do the same on our side. And we then check that the codes we get are the same as the ones they provided. If so we are good to go. Here's how you do it. You move into the directory where the text files with all their md5sum keys are stored. You can then check them all at once by running the md5sum checking command;

```{bash}
md5sum --check *.md5 >> md5sum.checks.txt
```

This is how you interpret this command (left to right). Execute the md5sum command in --check mode on any (*) file ending with ".md5", and iteratively output (>>) the result(s) into a new text file called md5sum.checks.txt (and this file will be saved in '.' - i.e. where you are now). The --check parameter is pretty helpful because it will run our md5sum command on each file, and after doing so check for the existing md5sum for each file (in .) and --check to see if they are the same or not. However, before we run this there is one very important lesson to learn: Scripting. The above code could just be run on the command-line, where you are already. However, I tried and it's being slow and even with an interactive job as we seen before it timed out. Therefore, we will make our first script. This is how the majority of our "real" work will be done. Essentially what you do is write a bunch of instructions (like the above md5sum command) in a letter (script) which is then submitted to the real "heavy lifting" parts (nodes) of the supercomputer. You can start writing one of these scripts using the nano command, followed by what you want the script to be called:

```{bash}
nano checkingmd5sums.sh # the .sh format means shell script, which is essentially just a text file.
```
The above will open up an empty text editor where you can write you script. Here is what the top of your script will look like:

```{bash}
#!/bin/bash    # This tells whoever (namely, the HPC node) in what language your script is written.
# These #SBATCH lines below specify how you want the script to be executed and some details [ DELETE THIS LINE ]
#SBATCH --job-name=download        # You can name it.
#SBATCH --partition=medium         # Which partition it should be run on (short, medium, long, ...)
#SBATCH --nodes=1                  # How many computer nodes should your code be split across
#SBATCH --ntasks-per-node=1        # and how many tasks per node.
#SBATCH --mem-per-cpu=8G           # using how much memory each.
#SBATCH --mail-type=ALL            # if you want to receive email updates (handy for long jobs)
#SBATCH --mail-user=<your_address@email.co.uk> # and where they go to. You can delete these lines if not wanted.

# Note that above is the one time I can think of where #'s are read. You should delete those comments before running.
md5sum --check *.md5 >> md5sum.checks.txt # Then your code afterwards
```

It is too much work to describe what all of this means in much detail, as we have a lot to get through. But these are all standard on SLURM HPCs, like ARC. Whilst not all HPCs are SLURM, in practice they are all much the same thing with slightly different words and formatting. Once you've finished writing your script, you can save it by clicking ctrl+o then selecting "yes". You will now have your newly written .sh script in . which you can take a look at using the concatenate (cat) command, which, unlike head, will print the entire file onto your screen. It's generally a good idea to check your script before submitting it. 

```{bash}
cat checkingmd5sums.sh
```

If you're happy there's no mistakes, you can submit a script to ARC using the following command:

```{bash}
sbatch checkingmd5sums.sh
```

and can check it's status as well as the status of any other of your submitted jobs using the command 

```{bash}
sacct
```

You will see it be "pending" for a while. This is because you are requesting some resources from ARC, but so too is everybody else on the system. Your job is therefore queued until slurm can conveniently schedule your job. The more resources you request, the longer you will probably be in the queue. You will then see the status of your job change to "running", at which point slurm is executing your code and you will see your workspace start to change, namely the creation of the md5sum.checks.txt file and it being filled up with the checking results. Eventually the job will be "complete", and the job is finished, and you are provided with a sort of receipt from slurm about how it went in the form of a <slurm-jobID>.slurm file. If you ever need to kill at running job, you can do it by entering 

```{bash}
scancel <jobID> # this ID will be output on the screen after you submit and show up when you sacct. 
```

You can cat the .slurm file and also the md5sum.checks.txt file to take a look and them and confirm if your data is OK.

### What Did We Get?
Now that we have confirmed the data got to us safely, let's take a minute to appreciate what we have just gotten from them. We have a directory for our experiment. Inside it is another directory and a single html file. Don't bother looking at the html right now - not that you can on the HCP anyway (you have to transfer html and image files to your PC to look at them, which is a regular annoyance - more on this later). But know that it lists all your files and how many reads they each contain and their sequencing barcodes and that's about it. The directory we were just in contains the md5sum files we just checked, with each one of course being associated with a sequencing file. For instance; 

```{bash}
143-BR6-GLUT-WT-DOX-D0_R1_001.fastq.gz 
```

We might first check how many of these files we have. We can do this as below;

```{bash}
ls *.fastq.gz | wc -l # left to right reads ls all files ending in fastq.gz, and input that output ("|") into the word count command, counting by line.
```

We have 288 such sequencing files, meaning 144 samples. Is this as we expect? You will know what their descriptions relate to more than me (hopefully). But here's some sequencing-related stuff we can tell about each. Each sample comes in a pair, with an R1 and an R2 set of reads (forward and reverse, for paired-end sequencing). They are in fastq format (see below). And they are compressed (in gzip format). This is pretty standard for sequencing data, which can end up taking up a lot of space very quickly, so thankfully most tools are quite happy handling them in their compressed format. If we want to we can decompress one and look at the top few lines by entering (takes a while...);

```{bash}
gunzip 143-BR6-GLUT-WT-DOX-D0_R1_001.fastq.gz # unzips the file
head 143-BR6-GLUT-WT-DOX-D0_R1_001.fastq # head shows the top 10 lines of its input file. You can change this number e.g. head -n 15 <input>
```
You will see the standard file format (fastq) for raw NGS data, be it DNA or RNA. Each read has a four-line format; (1) A header line with information about the read, including the machine and lane information and the adapter used. 
(2) The read itself (CGTA). (3) A plus line, which is largely for historical reasons. (4) A string of symbols, one for each base in the read, indicating the quality of base-calling at each base. These are ASCII-encoded (a typical thing for computer nerds, so I'm told). 

```{bash}
head -n 4 143-BR6-GLUT-WT-DOX-D0_R2_001.fastq

@A01641:290:HKKNTDSX5:1:1101:2103:1000 2:N:0:TTGCCACT+GGGAACTG
GCAGACCAGCCCTGGCGGGTGTGGCCGTCAGGCTTCCTGGAGCAGGGAGTGGGCTGGAGCTGGGGCTGATCTCAGCCACCCTGTGTGCTTGCAGTTTCATGTCTTCGCTGTTGGTTCGCTGGAAGAAGTTGTCAGCACTTTTGCTCCGTC
+
FFFFFFFFFFF:FFFFFFF::FFF,F:FF:FFFFFFFFFFFF,:FFFFFFF:FFFFFFFFFF:,FFFFFFFFFFFFFFFF,FFFFFFFFFFFFFF,FFFFF::,FFFFFF:FFFFFFFFFFFF,FF::F,FFF,F:,FFFF:FFF:FFF,

gzip 143-BR6-GLUT-WT-DOX-D0_R2_001.fastq
```

# C. Checking Raw Data Quality
You will now do the first interesting task and utilise that fourth quality-score line to check the sequencing quality of your data. You will do this using the packages _FastQC _and _MultiQC_, two widely used bioinformatics packages that can be used on both short and long-read DNA and RNA-sequencing data (perhaps others, too). Because you have a lot of data, we have to learn some new coding stuff, but we will break it down. The logic is like this. First we, one by one, input each of our fastq.gz files into fastqc. This will do a whole bunch of stuff and output data about the quality of reads in that fastq file. Once we have done that on every file, we can compile all the outputs into a single, experiment-wide quality review with multiQC. Because fastQC is such a common utility it has already been installed on the HPC as a module. If it hadn't we would have to install it using conda. We will want the outputs to save in a different directory so we can stay organised, so we will make that directory first. After loading fastQC we can run it on a single file like so;

```{bash}
mkdir /data/ocdm-lmna-mutrnasec/LMNA_RNAseq_Analysis/quality/raw/ # this is an absolute path and is recognised from anywhere you are, i.e. regardless of what . currently is.
module load fastqc # loading the package: you can check which packages are available on the HPC using - module avail
fastqc <input.file.fastq.gz> -o /data/ocdm-lmna-mutrnasec/LMNA_RNAseq_Analysis/quality/raw/
```

That would be just fine for one file, but doing that one-by-one for 288 files would be extremely tedious and take ages. So we will write another script to do them all at once. I suggest you write and save all your scripts in the same directory with numbered names. E.g. You might call this first script something like 1_rawQualityCheck.sh, which will look like;

```{bash}
#!/bin/bash

#SBATCH --partition=long
#SBATCH --nodes=1
#SBATCH --exclusive
#SBATCH --array=1-288

module purge
module load FastQC/0.11.9-Java-11

infile=$(ls /data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/40-929827723/00_fastq/*.fastq.gz | head -n ${SLURM_ARRAY_TASK_ID} | tail -n 1)
outdirectory=/data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/quality/raw/

fastqc ${infile} -o ${outdirectory}
```

Here is how to translate this script line-by-line (after describing the language it is written in and loading fastQC). Create a variable called infile, which will be the result of listing our 288 files ending in .fastq.gz, taking the top SLURMM_ARRAY_TASK_ID (each number between 1-288: set by the last SBATCH line) number of rows, and then the last line of that once more (to get down to just one file at a time). Create another variable called outdirectory, which will be a subdirectory called raw in a directory called quality. Then run fastqc on the infile and save the results to the outdirectory. What would _usually_ happen when you submit a script like this (called an array script, due to the way we split up the input list), is to _simultaneously_ take all of the possible infiles (files 1-288) and run fastQC on them, meaning you have a lot of stuff (it's never really _all_ of them at once, but bunches of them) happening at once. However, the HPC we are using sees us as second-class citizens because we aren't paying them and so even using this code, it will only run one file after the other. E.g., making it massively slower. Moreover, for the same reason, we cannot run jobs longer than 24 hours, which isn't great when we want to run a long job like this. But in the end it finished.  We now have 288 quality reports for the raw data in /data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/quality/raw/, with each sample having two (technically three - the slurm files) output files: a .zip file with all the results packaged up as text inside, and a .html file which gives you a convenient web page to browse through. This .html file covers most of the basic stuff you will want to know about your data to assess if the sequencing went smoothly, including the number of reads, the per base quality score distribution across your reads (expected is R1 is better than R2 and quality drops off the longer the read gets), per sequence quality score, per base sequence content (AGCT), per sequence GC content (should match organism being studied), per base N (missing base call) content (should be very low), sequence length distribution (should be the length of your reads), sequence duplication level (number of times a sequence is duplicated - for RNAseq should be relatively high), overrepresented sequences (also relatively high due to lots of reads coming from highly expressed genes, also adapters), per sequence adapter content (usually minimal e.g. <2%). Note that a traffic light system (green/amber/red) is used to give warnings about each of these. However, it is based on the assumption of DNA. These assumptions often do not translate to RNA experiments, so need to be interpreted with a little care (or simply ignored...). I don't have time to go into detail on the interpretation of these results, however if you want to feel more confident there are many videos on YouTube, e.g. this one, from a course I did (https://www.youtube.com/watch?v=FhyOYN_PWh8&ab_channel=SimonCockell). What you could do now is to transfer all of your FastQC .html files onto your local device to open them up and assess the quality of all of your samples one-by-one. However, this of course would take a million years and wouldn't really help you to gain an understanding of the quality of your data overall. Thankfully, there is another tool called MultiQC, which takes as input the .html files you just created and summarises them into a single experiment-level quality report. It's super easy to use. You simply point the function at the directory where your .html files live. My script doing this is shown below.

```{bash}
#!/bin/bash

#SBATCH --job-name=lmnaMultiQC
#SBATCH --partition=medium

module purge
module load MultiQC/1.9-foss-2020a-Python-3.8.2

datadirectory=/data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/quality/raw/

multiqc ${datadirectory} -o ${datadirectory}
```

Here's how the script can be understood line-by-line. It is written as a bash shell script, and the submitted job will be called lmnaMultiQC and submitted to the medium partition. Remove any currently loaded modules and then load MultiQC. Set quality/raw/ as a variable called datadirectory and run multiqc on that directory, and send the results to that directory too (then save with ctrl + O and exit with ctrl + X, and submit with sbatch). Nicely, multiQC doesn't take very long. It produces a .html and a zip file. Once your job is finished (can check by typing sacct) you can pull the .html file off the HPC using the double arrow icon on the right-hand-side toolbar and connect to the project directory using ssh. Then, click and select the file and press the download button. This will allow you to send it to somewhere on your PC and then open it by simply clicking. The results will be much the same as the single sample fastQC report, but visualised including all samples simultaneously. There's a few things I noticed from looking at the QC report. (1) There's quite a bit of variability in the number of reads across samples. Whilst this is quite a bit more variability than one usually sees, and should probably be kept in mind and included as a covariate in downstream modelling if possible (i.e. if it's not totally confounded with groups), all samples nonetheless had a good enough depth to produce decent results. I don't want to give a hard-and-fast rule on what is "enough" reads because this ultimately depends on the experiment, but it is often said that 10M is an absolute minimum, and that 30M is good. Anything above is pretty happy. However, it always depends. For instance, if you've done an rRNA-depletion protocol then you might want greater depth, because you're expecting to lose a lot of reads across coding sequences. (2) The reads are "good" quality. I've put quotations around "good" because what this really means is that the basecalling (i.e. confidently ascertaining if a nucleotide is a CGTA) is good, not if the reads will be helpful to answering the scientific question per se. These days, reads are always good quality. If they aren't, something quite significant has gone wrong. (3) The GC content distributions looks good for human samples, except for a small proportion of reads that have ~100% GC content. This is pretty interesting and I haven't seen it before. Not sure what to make of it. Something to keep in mind and move forward. (4) There is considerable adapter contamination. I've actually never seen this much before. By 100bp into the read all samples have noteworthy adapter sequence content (5-20% of reads in the library). By 140bp all samples had much too much adapter content (40% of reads per library). There's two main causes for adapter contamination - short insert size (i.e. the RNA molecules sequenced were shorter than the number of sequencing cycles/read length, leading to 3' adapter sequencing) and adapter dimerization (caused by insufficient input material leading adapters to preferentially bind to each other and be sequenced)[for more information see this short discussion: https://www.ecseq.com/support/ngs/trimming-adapter-sequences-is-it-necessary]. Given our adapter contamination comes largely at the end of the reads, the cause is largely short insert size. This might sound catastrophic for the experiment, but there are means to remove adapter sequences from reads. And provided we still have sufficient sequencing depth after their removal, we shouldn't have major problems. However, what I expect is that this will exacerbate the read depth variability already observed, which could itself be limiting downstream. 

# D. Adapter Trimming and Quality Processing
We will now do some processing of the data to make it most suitable for downstream statistical modelling. This is done largely by doing two things. Removing adapter sequences from reads and also looking for low-quality bases at the 3' of the reads and sequentially removing them until quality bases are reached. There are a number of tools that achieve this same goal, with the simplest probably being trimalore! The script is pretty simple, but has one consideration. This is that our forward and reverse strands need to be trimmed together, and so we cannot simply just input all our files into trimGalore! as we have done for previous scripts. To achieve this, it's first simpler to create a list of all of our samples. This can be done as below:

```{bash}
ls /data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/40-929827723/00_fastq/*.fq.gz | cut -d '_' -f 1 | uniq > sample_ids.txt
```

The above lists all of the raw fastq.gz files (as well as their full path! because we listed the full path to begin with - important!). It then outputs that list (|) into the next function, where we cut each string wherever there is a '_', and keep only the first chunk that's produced. These first chunks (or fields, hence '-f') are actually the sample names, excluding other stuff that changes such as lane, R1 and R2, and whatever else. We then forward this new output (|) into a final function where we remove duplicate entries, so each entry is unique (note our initial list was sorted already - uniq requires the input to be sorted to work properly). We then save (>) the unique list as a file called sample_ids.txt (in .). Now that we have a list of our samples, we can input them to trimGalore! My script for this is shown below: 

```{bash}
#!/bin/bash

#SBATCH --partition=long
#SBATCH --nodes=4
#SBATCH --ntasks=4
#SBATCH --cpus-per-task=4
#SABTCH --mem-per-cpu=50G
#SBATCH --array=1-144
#SBATCH --job-name=lmnaTrim
#SBATCH --mail-type=ALL
#SBATCH --mail-user=danphillips28@hotmail.co.uk

module purge
module load  Trim_Galore/0.6.5-GCCcore-8.3.0-Java-11-Python-3.7.4
module load  FastQC/0.11.9-Java-11

outdirectory=/data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/40-929827723/trimmed_fastq
qualityoutdirectory=/data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/quality/trimmed/

sample=$(cat /data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/40-929827723/sample_ids.txt | head -n ${SLURM_ARRAY_TASK_ID} | tail -n 1 )

R1=$(echo "${sample}_R1_001.fastq.gz")
R2=$(echo "${sample}_R2_001.fastq.gz")

trim_galore --cores 4 --phred33 -q 20 --paired --fastqc_args "--outdir ${qualityoutdirectory}" -o $outdirectory ${R1} ${R2}
```

Here's how we read this script line-by-line (after the sbatch lines). Remove all currently loaded modules and then load trimGalore! and also fastQC. Make "trimmed_fastq" our outdirectory (you'll have to make this directory beforehand) and quality/trimmed our qualityoutdirectory (again, need to make sure this directory exists first). "Sample" will be the contents of a text file listing all of our samples, selecting the top n, and then the last 1 of those, where n equals an iteration of every number between 1-44 (due to the #SBATCH --array=1-144 line). What this means is that the script will be run 144 times, each time "sample" being a different one of our sample IDs. We can then "rebuild" our forward and reverse reads by "echoing" whatever "sample" is (i.e. simply prints it to the screen) and adding on the rest of the stuff that usually follows them in the file names. With our script now having a handle on each sample independently, including being able to identify the two files for each, we input those files (R1 and R2) into trim_galore using 4 computing cores, specifying the way the quality scores should be interpreted (--phred33), a quality threshold of (Phred) 20 (below this bases will be trimmed), automatic adapter trimming (default - trimGalore! will detect the adapter sequences used from the first million reads per sample), and also that we want to automatically run fastQC on the output reads afterwards, sending them into the qualityoutdirectory we specified before, and the trimmed reads into outdirectory (inputs files R1 and R2 come last). So, this script took ages - 10ish days, but thankfully wasn't killed for some reason... But anyway, it's done. 

# E. Checking Trimmed Data Quality 
As a challenge, you should now try to run multiQC on the trimmed fastqc reports and see the effect of trimming! 

# F. Quantification of Transcript Isoform Expression
So after trimming the reads look good. There actually isn't much extra heterogeneity in read depth per sample which is good. Quality per base has virtually no differences because all the reads were already high quality before trimming. However, in the adapter content section you will see there is now negligible adapter content. There is also no widespread overrepresented sequences (we had a discussion about poly-G sequences, I don't think this is widespread or prolific enough to warrant treating).  Therefore, we have our "clean" reads which we are ready to work with to begin studying the transcriptome. What we want to do is get expression estimates for every isoform in the transcriptome for downstream differential expression analyses. We will use the commonly used tool called salmon. What will be done is essentially to take our reads and see where they best match the reference transcriptome, and quantify how often reads map to different transcript isoforms. Each time a read maps to a given isoform is one "count" (i.e. tally) for that isoform. This simple logic is the starting point for RNA-Seq analysis. 

## Indexing the Transcriptome
However, the transcriptome is a big place. And to do this quickly (a substantial constraint for us), salmon requires us to "index" the transcriptome so it can be searched through most effectively. So, in the script below, we will download the human GRCh38.p14 (v44) reference transcriptome and genome annotations we will use (from Gencode, https://www.gencodegenes.org/human/release_44.html) and index them using salmon.

```{bash}
#!/bin/bash

#SBATCH --job-name=salmonIndex
#SBATCH --partition=long
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=12
#SABTCH --mem-per-cpu=36G

module purge
module load Salmon/1.4.0-gompi-2020b

cd /data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/index/

wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_44/gencode.v44.transcripts.fa.gz
gunzip gencode.v44.transcripts.fa.gz
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_44/gencode.v44.annotation.gtf.gz
gunzip gencode.v44.annotation.gtf.gz

salmon index -t gencode.v44.transcripts.fa -i gencode.v44.transcripts.index -k 31 --gencode -p 12
```

The script can be read as follows (after the SBATCH lines). Load salmon and change into a new directory called "index". Download (wget) the transcripts fasta file (sequences of the transcripts in hg38) and unzip it, and download (wget) the v44 genome annotation and unzip it. Then input the v44 transcript files into salmon index telling it to call our new index directory gencode.v44.transcripts.index, and that the transcripts are in --gencode format and that we want the transcriptome to be indexed using kmers of 31bps and using 12 computing threads. The kmers 31 part refers to the fact that the long transcript sequences are broken up into smaller sequences so that it is computationally simpler to map our reads against them. We are going with 31 because this works best with sequencing reads above 75bp (we don't need to explore this here I've done it for previous experiments). This can often take a while to run, and it is therefore wise to keep these indexes for use in later projects (since they are reusable). However, the v44 came out after my last project and I'm excited to use it, so we are running it here!

## Transcript Isoform Quantification
Now that it has been indexed we are now ready to map our reads against the transcriptome (at isoform resolution). We will use salmon again this time using the "quant" call. Like trimming, this step requires our forward and reverse strands for each sample to be handled together. The script is below.

```{bash}
#!/bin/bash

#SBATCH --job-name=lmnaQuant
#SBATCH --partition=long
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=16
#SABTCH --mem-per-cpu=36G
#SBATCH --array=1-144

module purge
module load Salmon/1.4.0-gompi-2020b

insample=$(ls /data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/trimmed_fastq/*.fq.gz | cut -d '_' -f 1 | uniq | head -n ${SLURM_ARRAY_TASK_ID} | tail -n 1)
sampleID=$(echo ${insample} | cut -d '/' -f 7)
Read1=$("${insample}_R1_001_val_1.fq.gz"}
Read2=$("${insample}_R2_001_val_2.fq.gz"}

outbasedirectory=/data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/quantifications

salmon quant -l A \
             -i /data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/index/gencode.v44.transcripts.index/ \
             --seqBias --gcBias --posBias \
             -1 ${Read1} \
             -2 ${Read2} \
             -o ${outbasedirectory}/${insample}/
```

The trimming script was similarly organised to this one, so I will only describe the call to salmon quant, which will read like this. Run salmon want using automatic (A) detection of library preparation and the index we just made as (-i) index, and employ inbuilt correction mechanisms (--seqBias, --gcBias, --posBias). The inputs will be R1 and R2 we built earlier in the script for a given insample and the outputs will go into a sub-directory with the name of the sample being quantified inside a outbasedirectory called "quantifications" (which should be made beforehand). You can then save the script again with ctrl+O followed by "yes" and subsmitting it with sbatch (reminder: you can check the status with sacct and kill with scancel).  This will run for some time, and you will see directories named after each sample being created as it runs. Each of those directory will be filled with a bunch of stuff. Two outputs are particularly important and assuming your job has finished you should take a look at them. The first is the .log file. This is essentially a read-out of what is happening as salmon quant runs on a given sample. It will state the options and parameters salmon quant is using in case you need to check again in the future, the number of reads being processed, if they're paired or not as well as the library type (or predicted library type) of the data, as well as the percentage of reads that have been confidently mapped to the reference transcriptome index. This is another metric that should be treated with care. This is the main thing I look for in the .log file, and you should always check it. Mapping rate is of course influenced by the quality of your reads, but really what drives mapping rates are the quality of the reference annotation and read length. For humans, which has the most detailed reference annotation, we really expect a mapping rate of around 90% or better (for our case), and this is indeed what we have. However, another factor is the sequencing protocol. We have a poly-A library, meaning our sequences are largely from exonic sequences which are better annotated and make up the bulk of the reference transcriptome we are mapping against. However, if we were dealing with an rRNA-depleted library, where a substantial amount of reads come from non-coding and even (possibly repetitive) intergenic sequences, mapping rate is expected to be substantially lower (e.g. >40% for BHF). The main output of salmon quant is the .sf file. This file contains the number of times reads mapped to each transcript isoform in the transcriptome (NumReads). For each isoform it also states the length of the sequence, the effective length of the sequence (an estimate of the length of the sequence, after taking into account various factors expected to bias sequencing and mapping to this region, such as fragment length distribution and GC- and sequence-biases), transcripts mapping per million mapped reads (TPM). For more information about this important file and other outputs of salmon quant see the following link (https://salmon.readthedocs.io/en/latest/file_formats.html). The generation of these salmon quant.sf files marks the end of the first phase of this RNA-Seq analysis pipeline, where we turn the "heavy" raw data into processed and "lightweight" expression data for statistical modelling. You should now download the directory containing all these salmon quant folders (/data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/quantifications) onto your computer somewhere. It's also a good idea to download the reference material you have used (.fa and .gtf files) too. With all of that packaged up into a convenient space on your PC we can start asking questions about isoform and gene expression in the samples! 

# Installing R and Studio
We are now starting phase two of the pipeline where we will conduct statistical modelling of the expression data. There are lots of ways this can be done, but the most common is to transition from the HPC and into a statistical programming environment called RStudio. RStudio is essentially a graphical user interface used to code on the R platform. Using it therefore requires installing both R (https://cran.r-project.org/bin/windows/base/) and RStudio (https://posit.co/download/rstudio-desktop/). Once installed, you can open RStudio and have a look around. There's four main panels in RStudio that are worth mentioning before they get filled up with stuff. At first you might find it hard to keep track of what is going on in each but that's normal. Under default settings, the layout is like this: In the top left is the "source" panel. This is like your HPC "script". In fact, in RStudio it is also called the script. You write your code in here, and when it's finished you can "run" it like on the HPC, except in RStudio it doesn't get "sent away" to run but instead runs right in front of you on the screen. One difference however is unlike our HPC scripts, now we can run bits of code within our script without running the whole thing. We can do this by either clicking anywhere on the line of code you want to run and pressing ctrl+enter, or by highlighting any chunks of code you want to run and pressing ctrl+enter. Running code like this will essentially send it to run outside of the script, in the "console" panel underneath. You can also write and run code directly in the console panel rather than writing and submitting it above in the script, but your code will "disappear" after submitting, unlike in the script where it remains. Accordingly, the script is kind of like where you build up your "correct" code and the console can be used as a bit of a more exploratory "scratch pad". For quicker exploration in this scratch pad you can go back over previously submitted chunks of code using the up and down arrows, once clicked onto the command line. Much of what you do in R is create "objects" and "variables" like we did on the HPC, for instance when we listed a bunch of files and saved the list to a new file using > outputfile.txt. However, in RStudio you save the other way round, for instance like;

```{r}
objectBeingCreated <- code_to_create_the_objectBeingCreated
```
Running this code using ctrl+enter either from the source panel or the console will lead to objectBeingCreate being created and stored in the panel on the top right, called your "environment". This is essentially an inventory of what your code has created so far and some details about them, such as their data format, how big they are, number of rows and columns, and other stuff largely dependent on the format of the object. In the bottom right panel is the "output" panel. You might feel like the top-right panel we just described should really be the output panel, however there's one special thing about this bottom-right panel, which is that it is where plots will be generated. And an awful lot of what is done in RStudio is to output plots. 

## Starting Analysis in RStudio
This is what I tend to do when starting a new analysis in RStudio. Firstly I create a new file to write my code in. I purposefully didn't choose to use the word "script" there (which you would do by going to the top left of the window to "file", and selecting to open a new script), because I virtually always write my code in something called an Rmarkdown file. You don't have to, but I encourage you to do this too. An Rmarkdown file is a file that you write your R code inside, but using an additional (but very simple) layer of code (called markdown) which tells RStudio how to read the R code. Essentially, after a chunk of "yaml" code at the top of the rmarkdown script telling RStudio it is to be read in markdown and some other formatting stuff, the only major difference to a normal R script is that your code goes inside chunks, such as below:

```{r}
# ```{r Name of Chunk Goes Here}
# <Your_R_Code_Goes_Here>
# ```
```

However, you don't use the #s at the start of the lines. I have to add them because this Wiki itself actually uses markdown to format it's output html - what you are reading now. Underneath the page you are reading now are bits of text with code as you see above inside those triple back tick "chunks". By simply changing to code inside those little (or large, it's up to your how much code goes inside each), you get a bunch of extra functionality. Firstly, your code and it's output (like the page you are currently reading), can be saved as a scroll-able html page (or pdf, or something else, you can choose). These are super handy because they can be made to be interactive so you can send to collaborators for them to explore the data easily. It's also good because you can write about what you are doing and why at each step, and then see all the code you have used to do it. It is perfect for documenting your analysis and making it reproducible. Maybe of interest to you is to know that there are extensive options for formatting rmarkdown outputs, in terms of aesthetics and typesetting. Indeed, you can (if you wished) spend time to make your markdown very pretty and formal-looking. With some extensions it is even possible to write whole scientific papers and books (or thesis!) using rmarkdown that look amazing! and offer really cool functionalities. With all that said, you can now open up a new script or rmarkdown file, name it what you want and save it inside your folder containing the quant files. The reason it goes inside is because in your code you will reach into the quant files, and by default RStudio will look for them in the same directory where the script itself is saved (unless specified otherwise). For more information about writing a new rmarkdown file see this link (https://rmarkdown.rstudio.com/articles_intro.html). 

In the first chunk we will do a setup chunk for markdown. This states the parameters for "knitr", the package which rmarkdown uses to "knit" and format all the code together into a single output at the end:

```{r}
# ```{r setup, include=FALSE}
# knitr::opts_chunk$set(echo=TRUE, warning=FALSE, message=FALSE)
# ```
```

In the second chunk we will load some libraries. What this is doing is loading a bunch of stuff other people have made to do cool stuff. It's a bit like loading your toolbox with tools you plan to use on your project. One of the main reasons for R and RStudio's popularity is that it is fully open-source and community-based. What this means is that anybody can create new features, such as functions to make common tasks more simple or cool plots, and make them available to anybody who wants them in the form of packages/libraries. You install these packages using code like this;

```{r}
install.packages("ggplot2")
```

Running this code will install a named package, in this case ggplot2, which is the most common package for plotting in RStudio. You'll start with basically no packages, so before starting to analyse your data you will have to install a bunch. You want to end up with the following list of packages and to load them as below. We also create a custom "not in" function at the bottom of this chunk. More on this later on. 

```{r}
library(rmarkdown)
library(tinytex)
library(knitr)
library(tidyverse) 
library(tximport)
library(Glimma)
library(matrixStats)
library(cowplot)
library(data.table)
library(patchwork)
library(readr)
library(plyr)
library(plyranges)
library(readxl)
library(limma)
library(edgeR)
library(gt)
#library(DT)
#library(plotly)
library(statmod)
library(ggrepel)

`%ni%` <- negate(`%in%`) # Creating the "not in" function
```

Often there will be an error saying something about the package not existing when you try to install. This is because RStudio needs to be told exactly where to find the data from which to build the package, which can be stored in special repositories. I generally recommend googling "install R <nameofpackage>" for each one and copying and pasting (and then running) code like below for each one.

```{r}
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("limma")
```

Each will look slightly different and will generally be the preferred method for installing the package. The above will install the package "limma", which is the main package we will use to analyse the expression data, which will be installed using the package BiocManager (in full, Bioconductor Manager), which is a package used to install other (biology-related) packages available in the "bioconductor" repository. Bioconductor is a hub for biological programming using R and stores a lot of the mainstream packages as well as serving as a forum for their usage (https://support.bioconductor.org/). If you end up doing bioinformatics regularly you might consider making an account on here. You will go to this site (and others, such as bioStars and stackoverflow) regularly to find out why your code doesn't work and ask questions to the developers of packages, who are surprisingly available and often respond to help. This will also generally happen on gitHub (the website we are on now), mentioned right at the beginning. Note that for all functions in R [like library()], you can get a help manual telling you how to use it by typing e.g. ?library. This will tell you what data it expects as an input and what it will provide as an output, as well as any parameter options. 

# 1. Importing Expression Data
Assuming you have installed all the packages we can move on. We will start by loading in the data describing the samples and do some formatting. One key point here is the use of the $ symbol, which in R is one way to specify a column. For instance, below we load in the sample sheet and call it "targets". Like on the HPC (using the bash language), in R you can look at the top lines of an object (depending on its format) by entering head(yourobject), or you can look at the whole thing by simplying entering <yourobject>. Below we start tweaking the "names" column in "targets", which would be targets$names. This is the simplest way to handle columns. Another way which is sometimes necessary is like this: targets[, "names"]. Here, targets is the object. We then use square brackets to essentially describe the coordinates within targets we want to subset, in the format [row number or name, column number or name]. When left blank, as in targets[, "names"], R will do no subsetting on rows and will return results for all rows, but only for the "names" column. The same applies for columns (after the comma). 

```{r}
# Import Metadata file with information about the cohort
targets <- read_xlsx("F:/LMNA_RNAseq_KP/data/lmna_targets.xlsx") # read in your study design

# Make a new column called group with values about the different conditions
# First we take the name column and replace the first "-" and anything before it with nothing "". 
# This removes the sample number.
targets <-
targets %>% mutate(group = sub(".*?-", "", targets$name)) 
# We then take that new column, and do the same again. This removes the biological replicate number.
targets <-
targets %>% mutate(group = sub(".*?-", "", targets$group))
# Then we take that same column again and replace hyphens with understores (they cause less problems)
targets <-
targets %>% mutate(group = gsub("-", "_", targets$group))

# Pull out and save sample Names in Same Order to Use Later
sampleLabels <- targets$name

# Adding Column Stating Depot of Each Sample
# Using mutate again, but this time based on some conditions. Reads as follow:
# For each row, if the value in the "name" column partially matches "ABDO", then Depot is ABDO,
# If the value in the "name" column partially matches "GLUT", then the value in Depot is GLUT,
# else it's "None". The same logic is repeated to annotate Day, cell line, and DOX or not DOX.
targets <-
targets %>% mutate(Depot = ifelse(name %like% "ABDO", "ABDO",
                           ifelse(name %like% "GLUT", "GLUT",
                                  "None")))
# Adding Day Column
targets <-
targets %>% mutate(Day = ifelse(name %like% "D0", "D0",
                           ifelse(name %like% "D7", "D7",
                           ifelse(name %like% "D14", "D14",
                                  "None"))))
# Adding Line Column
targets <-
targets %>% mutate(Line = ifelse(name %like% "WT", "WT",
                           ifelse(name %like% "GFP", "GFP",
                           ifelse(name %like% "MUT", "MUT",
                                  "None"))))

# Adding DOX Column
targets <-
targets %>% mutate(DOX = ifelse(name %like% "DOX", "DOX",
                                  ""))

# Retrospectively, we know Day and Depot explain most of the expression variability,
# So I have come back here to add a DepotDay columm, where the values are simply the 
# value in the Depot column pasted onto the value in the Day column, separated by _
# Adding Depot:Day Column for Colouring in MDS
targets$DepotDay <- paste(targets$Depot, targets$Day, sep = "_")

# We had some sample swaps. Here we unswap them. 
# I created a new file in excel with the names of to swap and what to swap them to.
targets_nameSwaps <- read_xlsx("F:/LMNA_RNAseq_KP/data/lmna_reswitching.xlsx") # read in your study design

# These names for some reason started with X, so we have to remove the Xs to make them match the other file.
targets_nameSwaps$OriginalNames <- gsub("^X","", targets_nameSwaps$OriginalNames) # ^ means "starting with"
targets_nameSwaps$OriginalNames <- gsub("\\.","-", targets_nameSwaps$OriginalNames) # \\ needs to go before symbols to stop them reacting with functions
targets_nameSwaps$NewNames <- gsub("^X","", targets_nameSwaps$NewNames)
targets_nameSwaps$NewNames <- gsub("\\.","-", targets_nameSwaps$NewNames)

# Remake targets by merging targets with the file of samples to be swapped, based on
# the names in the original file and the "OriginalNames" in the new file. 
targets <- 
  merge(targets,
        targets_nameSwaps,
        by.x = "name",
        by.y = "OriginalNames", 
        all = TRUE)

# Now we have the original file with a new column added for some of the samples stating the new name.
# They don't all have these new names (thankfully!) most of them are empty. So, we can complete the 
# swap by, if the sample has a new name to be swapped keep it there, if it doesn't add the original name.
targets <- 
  targets %>% mutate(name = ifelse(is.na(NewNames) == TRUE, name, NewNames))
                                                                        
# Finally, we create a new condition column, with all of these annotations pasted together.
targets <- 
  targets %>% mutate(condition = paste(Depot, Line, DOX, Day, sep = "_"))

```

In the next chunk, we will load in some reference transcriptome materials. One more bit of R code you will need to know is %>% which means to take the output of the code before this symbol, and make it the input for the code after this symbol. It is the special "pipe" function and means you can do lots of different stuff with a single input all on a single line of code, and is the equivalent of "|" written in bash. We will first load in the isoform-to-gene mapping reference, which I made on the HPC, and then reduce this to a gene ID-to-gene symbol mapping. Then we will add a column into our sample sheet saying where all of our expression files are located on the computer. Then we give these paths to a tool called TXimport, which will go and find them, pull them into R whilst doing some formatting and scaling, to give us the gene expression of all of our samples in a single (in the format of both raw counts and scaled transcript per million reads [TPM]). We then repeat this but generating expression data at transcript isoform resolution.

```{r}
# Import GENCODE Gene Annotation File (hg38, p13) 
gencode.v44.Tx2Gene <-
read.csv(file = "F:/LMNA_RNAseq_KP/data/gencode.v44.Tx2Gene.csv")

# The above file lists all the transcript isoforms annotated in the human transcriptome,
# followed by the gene is belongs to, and finally the name of that gene. We now want to 
# condense this into a gene-level annotation. We do this by removing the isoform column,
# and then collapsing duplicated rows.
gencode.v44.Tx2Sybmols <-
  gencode.v44.Tx2Gene[, c("gene_id","gene_symbol")] %>% unique()

# We will then add names to the rows, corresponding to the gene ID column (for downstream handling)
rownames(gencode.v44.Tx2Sybmols) <- gencode.v44.Tx2Sybmols$gene_id 

# Next we want to load in our expression data. Each sample is associated with a separate file. 
# We want to load all of them in to a single object, and do some formatting and normalisation too.
# This requires creating a column of paths to the respective Salmon Quant Files.
# The files in the salmon quant folder are the same as those in the "name" column in targets, so by 
# sticking the file path onto the front of the name column provides a true file path for each quant.sf.
targets$quant <- 
  paste0("F:/LMNA_RNAseq_KP/data/LMNAquantifications/data/ocdm-lmnamut-rnasec/LMNA_RNAseq_Analysis/quantifications/", targets$name)

# Finishing the path by adding the name of the file in each folder (quant.sf) and formatting as a path.
path <- file.path(targets$quant, "quant.sf") # Saving the paths for each file as an object.

# To import the expression data we use a tool called TXimport and provide our paths
Txi_gene <- tximport(path, # Paths to our files
                     type = "salmon", # Tells TXimport expression was estimates with Salmon
                     tx2gene = gencode.v44.Tx2Gene, # This is our transcript-gene mapping file
                     txOut = FALSE, # Do we want expression to be output at isoform resolution?
                     countsFromAbundance = "lengthScaledTPM", # Any Scaling When Creating TPM?
                     ignoreTxVersion = FALSE) # Whether to ignore the version of each isoform annotation.
save(Txi_gene, file = "F:/LMNA_RNAseq_KP/data/Txi_gene") # Saving the Gene-level raw expression data.

# Import and Process Raw Counts with TxImport at the Isoform Level
Txi_isoform <- tximport(path, 
                     type = "salmon", 
                     tx2gene = gencode.v44.Tx2Gene, 
                     txOut = TRUE, 
                     countsFromAbundance = "lengthScaledTPM",
                     ignoreTxVersion = FALSE)
save(Txi_isoform, file = "F:/LMNA_RNAseq_KP/data/Txi_isoform") # Saving Isoform-level raw expression data.
gc() # to do "gargbage" collection and free-up unused memory.

```

# Data Wrangling, Filtering & Normalisation
In the next chunk we will take our unprocessed expression data, do some more formatting, and filter and normalise the expression estimates into something more appropriate for statistical modelling. The first step is to turn our expression data into a DGEList object. This is a data format used by the package limma, which will be used to analyse the data. I don't have enough time to explain fully what this is like, but it can be thought of as a little "book" with different pages storing different kinds of information. For example, on one page you will have the expression counts of each gene in each sample. In the next you will have the TPM abundances of each gene in each sample. In the next you might have information about all of those genes, and so on. This "page" format is more properly referred to as a "list" in R, and a DGEList is a special kind of list catered for differential expression analysis. Another data format is a "matrix". This is basically a "spreadsheet" with columns and rows, but only numbers can be the values (row and column names go on the "outside" of the matrix). This is compared to a dataframe (or "tibble"), which also has rows and columns, but now values can be anything. E.g. numbers, letters, or whatever. Keeping track of what "class" your objects are is really important and is usually one of the main reasons for running into problems. You can check the class of a given object using class(yourobject). Basically what happens in this chunk is we use the raw counts to calculate counts per million reads (CPM: which scales the counts for library depth) and log2CPM (which follows a negative binomial mean-variance distribution, where, broadly speaking, lowly expression genes have high variability and highly expressed genes have lower variability). We also filter lowly expressed genes using the filterByExpr function from the edgeR package, which considers our experimental design and calculates a reasonable cut-off based on how many samples we have and which ones we are interesting in comparing. Then we pull out the CPM and log2CPM from these filtered counts. And finally we do between-sample normalisation using the trimmed means of M values (TMM) method implemented in the edgeR package. For more information about expression data formats and normalisation methods see here: https://www.reneshbedre.com/blog/expression_units.html].

```{r}
# Pull Out Raw Counts and use them to create a DGEList object, Annotating genes
# with their respective information in the gencode annotation file we made (but 
# making sure they are in the same order)
myDGEList <- DGEList(Txi_gene$counts,
                     genes = gencode.v44.Tx2Sybmols[rownames(Txi_gene$abundance),]) # annotation geneIDs by their order in counts
colnames(myDGEList) <- sampleLabels # Column labels will be the sampleLabels we extracted earlier.

# Pull Out Raw log2CPM Expression and Annotate
log2.cpm <- cpm(myDGEList, log=TRUE) # Saving as a matrix
log2.cpm.df <- as_tibble(log2.cpm, rownames = "geneID") # And turning into a dataframe 

# Pull out Raw CPM Expression and Annotate
cpm <- cpm(myDGEList)

# Filtering by Expression Levels Across Depots
filterbyexpr.keepers <- filterByExpr(myDGEList, group = targets$Depot)
myDGEList.filtered <- myDGEList[filterbyexpr.keepers,] 

# Extracting log2CPM Counts from Filtered Genes
log2.cpm.filtered <- cpm(myDGEList.filtered, log=TRUE)
log2.cpm.filtered.df <- as_tibble(log2.cpm.filtered, rownames = "geneID")

# Normalising the Raw Counts from Filtered Genes using TMM method
myDGEList.filtered.norm <- calcNormFactors(myDGEList.filtered, method = "TMM")
# Pulling Out Normalised log2CPM from Filtered Genes and Annotating
log2.cpm.filtered.norm <- cpm(myDGEList.filtered.norm, log=TRUE)
log2.cpm.filtered.norm.df <- as_tibble(log2.cpm.filtered.norm, rownames = "geneID")
#
```

Now we have our expression data in a bunch of different formats. One task for you is to check the impact of filtering on the expression data we have. Namely, how many genes did we have before and after removing those with low expression. Because each row corresponds to a single gene, you can check this by counting the number of rows. You have two options here, one is to do nrow(yourobject), which will output just the number of rows, and another is to do dim(yourobject) which will output the number of rows and then the number of columns. In the next chunk we will explore the expression data itself by looking at its distribution across samples before and after filtering and normalisation and so on. Two things to be said here: (1) wide and long data formats and (2) ggplot plotting logic. In a nutshell, wide formatting of data is when you have one row per sample. This is what our targets file looks like. You have e.g. sample1 one row one, with different columns like measurement1 (for sample1), measurement2 (for sample1), and so on. In long format, you have one row per observation. Here, you might instead have a "sample" column, with sample1 repeated 10 times, and a "measurement" column next to it, which goes like "measurement1", "measurement2", "measurement3", and so on. And finally, you would have something like a "values" column, firstly being the value for measurement1 in sample1, then the value for measurement2 in sample1, and so on. Both have their uses. One use of long formatting is that it makes plotting much easier, and it is what ggplot expects. I won't say too much about ggplot except for that I love it and you should too and it's by far the most popular method for plotting in R. In the chunk below we will use it to plot density distributions of our expression data before and after processing steps. ggplot works on a logic of layering and aesthetics. It's a slight learning curve but once you get the hang of it becomes highly intuitive and flexible. For illustrative purposes, here's the basis for the first ggplot below; ggplot() + geom_density(data = log2.cpm.long,  aes(x=Expression, colour=sample), size = .3, alpha = .5). Firstly, you call the ggplot() function, to create an empty canvas. You can then add (+) a layer on top of this. We will add a geom_density() layer, which is a ggplot function expecting inputs to plot density distributions (there are lots of flavours of these "geoms"). We tell the geom what our data is, which is our long-format log2CPM data (in one column) for all genes (in another column) for all samples (in another column). Because we are making a density plot, the y axis will be the density calculation. We want to know the density of expression, so we make the x axis the column called "expression" in our input. We also want to see the distribution specific to each sample, so we tell geom_density to colour the density lines by their associated "sample" in the input file. In the resulting plot, we can see, for each sample, the density of genes with varying levels of expression. With this "base" plot created, we can then add further layers literally on top of it, as well as change parameters using "theme". I won't go into this further here but it's a really fun rabbit-hole and helps you get really gorgeous plots. Feel free to reach out to me if you ever want help prettifying any ggplots. In the chunk below you will plot the raw log2CPM, the filtered log2CPM, and the filtered and normalised log2CPM data. We will then stick them together (using the patchwork package) simply using + again, which will stick them side-by-side (using / would put each one below the last). Then we save. Remember to change all output paths. 

```{r}
# Making Expression Long Format to Plot
# Raw Data
log2.cpm.long <-
tidyr::pivot_longer(log2.cpm.df,  "1-BR1-ABDO-GFP-D0":"144-BR6-GLUT-MUT-DOX-D0", 
                    values_to = "Expression", names_to = "sample")
# Filtered Data
log2.cpm.filtered.long <-
tidyr::pivot_longer(log2.cpm.filtered.df,  "1-BR1-ABDO-GFP-D0":"144-BR6-GLUT-MUT-DOX-D0", 
                    values_to = "Expression", names_to = "sample")
# Raw Data
log2.cpm.filtered.norm.long <-
tidyr::pivot_longer(log2.cpm.filtered.norm.df,  "1-BR1-ABDO-GFP-D0":"144-BR6-GLUT-MUT-DOX-D0",
                    values_to = "Expression", names_to = "sample")

# Raw Data
Expression_Density <-
ggplot() +
  geom_density(data = log2.cpm.long,  aes(x=Expression, colour=sample), size = .3, alpha = .5) +
   theme(legend.position = "none",
        legend.key.size = unit(.25, 'cm'), #change legend key size
        legend.key.height = unit(.25, 'cm'), #change legend key height
        legend.key.width = unit(.25, 'cm'), #change legend key width
        legend.title = element_text(size=8), #change legend title font size
        legend.text = element_text(size=6), #change legend text font size)
        panel.background = element_rect(fill = "transparent"), # bg of the panel
        plot.background = element_rect(fill = "transparent", 
                                   color = NA), # bg of the plot
        panel.grid.major = element_blank(), # get rid of major grid
        panel.grid.minor = element_blank(),
        panel.border = element_rect(colour = "black", fill=NA, size=1),
        axis.text=element_text(size=8, colour = "black"), 
        axis.title = element_text(size = 10, colour = "black"), # get rid of minor grid
        legend.background = element_rect(fill = "transparent", 
                                     colour = "transparent"), # get rid of legend bg
        legend.box.background = element_rect(fill = "transparent", 
                                         colour = "transparent")) +
       # scale_y_discrete(expand = expansion(add = c(0.1, 1.1))) +
  labs(x="Expression",
       y="Density Estimate") 

ggsave(Expression_Density, 
       filename = "F:/LMNA_RNAseq_KP/results/LMNArnaSeq.Expression_Density.png",  
       bg = "transparent", 
       width = 2, 
       height = 2)


# Filtered Data
Expression_Density.Filtered <-
ggplot() +
  geom_density(data = log2.cpm.filtered.long,  aes(x=Expression, colour=sample), size = .3, alpha = .5) +
   theme(legend.position = "none",
        legend.key.size = unit(.25, 'cm'), #change legend key size
        legend.key.height = unit(.25, 'cm'), #change legend key height
        legend.key.width = unit(.25, 'cm'), #change legend key width
        legend.title = element_text(size=8), #change legend title font size
        legend.text = element_text(size=6), #change legend text font size)
        panel.background = element_rect(fill = "transparent"), # bg of the panel
        plot.background = element_rect(fill = "transparent", 
                                   color = NA), # bg of the plot
        panel.grid.major = element_blank(), # get rid of major grid
        panel.grid.minor = element_blank(),
        panel.border = element_rect(colour = "black", fill=NA, size=1),
        axis.text=element_text(size=8, colour = "black"), 
        axis.title = element_text(size = 10, colour = "black"), # get rid of minor grid
        legend.background = element_rect(fill = "transparent", 
                                     colour = "transparent"), # get rid of legend bg
        legend.box.background = element_rect(fill = "transparent", 
                                         colour = "transparent")) +
       # scale_y_discrete(expand = expansion(add = c(0.1, 1.1))) +
  labs(x="Expression",
       y="Density Estimate") 

ggsave(Expression_Density.Filtered, 
       filename = "F:/LMNA_RNAseq_KP/results/LMNArnaSeq.Expression_Density.Filtered.png",  
       bg = "transparent", 
       width = 2, 
       height = 2)



# Filtered Normalised Data
Expression_Density.Filtered.Normalised <-
ggplot() +
  geom_density(data = log2.cpm.filtered.norm.long,  aes(x=Expression, colour=sample), size = .3, alpha = .5) +
   theme(legend.position = "none",
        legend.key.size = unit(.25, 'cm'), #change legend key size
        legend.key.height = unit(.25, 'cm'), #change legend key height
        legend.key.width = unit(.25, 'cm'), #change legend key width
        legend.title = element_text(size=8), #change legend title font size
        legend.text = element_text(size=6), #change legend text font size)
        panel.background = element_rect(fill = "transparent"), # bg of the panel
        plot.background = element_rect(fill = "transparent", 
                                   color = NA), # bg of the plot
        panel.grid.major = element_blank(), # get rid of major grid
        panel.grid.minor = element_blank(),
        panel.border = element_rect(colour = "black", fill=NA, size=1),
        axis.text=element_text(size=8, colour = "black"), 
        axis.title = element_text(size = 10, colour = "black"), # get rid of minor grid
        legend.background = element_rect(fill = "transparent", 
                                     colour = "transparent"), # get rid of legend bg
        legend.box.background = element_rect(fill = "transparent", 
                                         colour = "transparent")) +
       # scale_y_discrete(expand = expansion(add = c(0.1, 1.1))) +
  labs(x="Expression",
       y="Density Estimate") 

ggsave(Expression_Density.Filtered.Normalised, 
       filename = "F:/LMNA_RNAseq_KP/results/BHF.Expression_Density.Filtered.Normalisation.png",  
       bg = "transparent", 
       width = 2, 
       height = 2)



Combined.Density.Plots <-
Expression_Density + Expression_Density.Filtered + Expression_Density.Filtered.Normalised

gc() # garbage collection

```

What you should see is that in the raw log2CPM data, there is a very large peak of non- and lowly-expressed genes. This peak gets "chopped off" in the plot of filtered data, which looks much more typical. The plot of the normalised data looks pretty similar, but with lines (samples) grouping a bit more tightly (due to TMM normalisation being a between-sample normalisation approach). At this point I'm relatively happy the data is decently processed and so I like to save it, just in case. You never know when (or whom) might need it in future.

```{r}
save(targets, file = "F:/LMNA_RNAseq_KP/data/targets")
save(log2.cpm.filtered.norm, file = "F:/LMNA_RNAseq_KP/data/log2.cpm.filtered.norm")
save(log2.cpm.filtered.norm.df, file = "F:/LMNA_RNAseq_KP/data/log2.cpm.filtered.norm.df")
save(myDGEList, file = "F:/LMNA_RNAseq_KP/data/myDGEList")
save(myDGEList.filtered, file = "F:/LMNA_RNAseq_KP/data/myDGEList.filtered")
save(myDGEList.filtered.norm, file = "F:/LMNA_RNAseq_KP/data/myDGEList.filtered.norm")
```

# Exploring Sources of Variance
The next step is to explore sources of variance in our data. This is the most broad way to assess where differences in expression between samples is coming from. This serves two main sources. Firstly, to simply get an understanding of if and where expression differences might be coming from so we can statistically model them to learn more. Secondly, to discover if there are sources of variation which are significant but which we don't want to influence our downstream analyses, such as a batch effect. There are different methods to explore sources of variance, with the most well known being principal component analysis (PCA). Another is Multidimensional Scaling (MDS), which is subtly different (too subtleto warrant discussing here). My preference is MDS, because there is this package glimma (https://github.com/hasaru-k/GlimmaV2) which I really like which has a very simple implementation of MDS for RNA-Seq data which allows for user interaction and sharing. In the chunk below we will create an MDS plot using glimma and explore sources of variance in the data. We run this on the "clean" filtered and normalised data, because this is the data we have created to be most informative. The glimmaMDS() function is very simple, accepting (in our case) the DGEList limma object (also other data formats if you have used a different tool, such as edgeR or DESEq2) with our expression data, the targets file with information about our samples and their groupings. It will take some time to run but will create a html page which you can interact with to explore your data. Another purpose of plots like these is to identify outliers and dodgy samples, and it is how we originally found the sample swaps. If we are comfortable with the data we can move onto modelling them.

```{r}
# MDS of Filtered Normalised Genes
glimmaMDS(log2.cpm.filtered.norm, 
          groups=targets, continuous.colour = FALSE) 

# Removing the Batch Effect by Machine
#log2.cpm.filtered.norm.no.sex.batch.removed <- 
#  limma::removeBatchEffect(log2.cpm.filtered.norm.no.sex, targets$machine)

# MDS of Filtered Normalised Non-Sex Batch-Removed Genes
#glimmaMDS(log2.cpm.filtered.norm.no.sex.batch.removed, 
#          groups = targets, width = 1000, height = 500)

```

# Statistical Modelling
In the chunks below we will use limma to test for differential gene epxression (DGE) between different groups of samples in our dataset. This is where the "action" will happen. Before getting into it, I like to set variables with the statistical significance and expression fold change thresholds to be used, since they will come up repeatedly and makes changing the script easier. We can do this very simply as below:

```{r}
pval_threshold <- 0.01
lfc_threshold <- 0.05
```

The first step of conducting differential expression analysis using limma is to create a design matrix. This is a matrix which describes how your data will be statistically modelled. In our case its relatively simple, because we have a bunch of groups we want to compare, which are stored in the "condition" column. Which groups specifically we want to compare will be selected later. A nice feature of limma is it calculates observation- and sample-level weights which can be fed into downstream testing to make them more robust. These weightings are also effective for dealing with unbalanced sample numbers. More information about these weightings can be found here (https://scholar.google.com/scholar?hl=en&as_sdt=0,5&q=limma+with+quality+weights#d=gs_cit&t=1714583639489&u=%2Fscholar%3Fq%3Dinfo%3ARsngoGD5WycJ%3Ascholar.google.com%2F%26output%3Dcite%26scirp%3D5%26hl%3Den). The expression data and weights are used to fit linear models for each gene based on our experimental design. In our case we have a whole bunch of comparisons we want to do, so we make a matrix of all of these comparisons and use them to refit the data and then calculate test statistics using Bayesian moderated t-tests. The statistical thresholds we made earlier are then applied to the models and the results summarised. For more detailed explanation of these steps take a look at the original articles for limma, this pipeline (https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4937821/), or watch the statistical modelling videos (and any others, they're all very good) from this website (https://diytranscriptomics.com/). 

```{r}
# Designing The (Linear) Model from our Sample Data
design <- model.matrix(~0 + # Set the intercept as 0: Most convenient when comparing multiple different groups
                         condition, # Making the values in the "condition" column the group identities 
                       data = targets)
# The above will add the column name (condition) to the values in the design matrix. This is ugly and unhelpful
# so below we reset the column names to how they already are but removing "condition".
colnames(design) <-  colnames(design) %>% gsub("condition","",.) 

# Premodelling of the design to calculate observational- and sample-level weights to include downstream.
# Essentially reduces the impact of outlying gene expression values and samples in downstream modelling.
counts_voom <- voomWithQualityWeights(myDGEList.filtered.norm,
                                      design) # Is informed by the groups in our design matrix
# Fit linear model for each gene accounting for the quality weightings
fit <- lmFit(counts_voom, 
             design) 
# Make a list of contrasts which we want to test in our model
contrast.matrix <- makeContrasts(# Abdominal Day 0 - 
                                 ABD_GFP_doxEffect_D0 = ABDO_GFP_DOX_D0 - ABDO_GFP__D0,
                                 ABD_dox_v_WT_LMNA_D0 = ABDO_WT__D0 - ABDO_GFP_DOX_D0,
                                 ABD_dox_v_WT_LMNA_DOX_D0 = ABDO_WT_DOX_D0 - ABDO_GFP_DOX_D0,
                                 ABD_dox_v_MUT_LMNA_D0 = ABDO_MUT__D0 - ABDO_GFP_DOX_D0,
                                 ABD_dox_v_MUT_LMNA_DOX_D0 = ABDO_MUT_DOX_D0 - ABDO_GFP_DOX_D0,
                                 # Abdominal Day 7 - 
                                 ABD_GFP_doxEffect_D7 = ABDO_GFP_DOX_D7 - ABDO_GFP__D7,
                                 ABD_dox_v_WT_LMNA_D7 = ABDO_WT__D7 - ABDO_GFP_DOX_D7,
                                 ABD_dox_v_WT_LMNA_DOX_D7 = ABDO_WT_DOX_D7 - ABDO_GFP_DOX_D7,
                                 ABD_dox_v_MUT_LMNA_D7 = ABDO_MUT__D7 - ABDO_GFP_DOX_D7,
                                 ABD_dox_v_MUT_LMNA_DOX_D7 = ABDO_MUT_DOX_D7 - ABDO_GFP_DOX_D7,
                                 # Abdominal Day 14 - 
                                 ABD_GFP_doxEffect_D14 = ABDO_GFP_DOX_D14 - ABDO_GFP__D14,
                                 ABD_dox_v_WT_LMNA_D14 = ABDO_WT__D14 - ABDO_GFP_DOX_D14,
                                 ABD_dox_v_WT_LMNA_DOX_D14 = ABDO_WT_DOX_D14 - ABDO_GFP_DOX_D14,
                                 ABD_dox_v_MUT_LMNA_D14 = ABDO_MUT__D14 - ABDO_GFP_DOX_D14,
                                 ABD_dox_v_MUT_LMNA_DOX_D14 = ABDO_MUT_DOX_D14 - ABDO_GFP_DOX_D14,
                                 # Gluteal Day 0 - 
                                 GLU_GFP_doxEffect_D0 = GLUT_GFP_DOX_D0 - GLUT_GFP__D0,
                                 GLU_dox_v_WT_LMNA_D0 = GLUT_WT__D0 - GLUT_GFP_DOX_D0,
                                 GLU_dox_v_WT_LMNA_DOX_D0 = GLUT_WT_DOX_D0 - GLUT_GFP_DOX_D0,
                                 GLU_dox_v_MUT_LMNA_D0 = GLUT_MUT__D0 - GLUT_GFP_DOX_D0,
                                 GLU_dox_v_MUT_LMNA_DOX_D0 = GLUT_MUT_DOX_D0 - GLUT_GFP_DOX_D0,
                                 # Gluteal Day 7 - 
                                 GLU_GFP_doxEffect_D7 = GLUT_GFP_DOX_D7 - GLUT_GFP__D7,
                                 GLU_dox_v_WT_LMNA_D7 = GLUT_WT__D7 - GLUT_GFP_DOX_D7,
                                 GLU_dox_v_WT_LMNA_DOX_D7 = GLUT_WT_DOX_D7 - GLUT_GFP_DOX_D7,
                                 GLU_dox_v_MUT_LMNA_D7 = GLUT_MUT__D7 - GLUT_GFP_DOX_D7,
                                 GLU_dox_v_MUT_LMNA_DOX_D7 = GLUT_MUT_DOX_D7 - GLUT_GFP_DOX_D7,
                                 # Gluteal Day 14 - 
                                 GLU_GFP_doxEffect_D14 = GLUT_GFP_DOX_D14 - GLUT_GFP__D14,
                                 GLU_dox_v_WT_LMNA_D14 = GLUT_WT__D14 - GLUT_GFP_DOX_D14,
                                 GLU_dox_v_WT_LMNA_DOX_D14 = GLUT_WT_DOX_D14 - GLUT_GFP_DOX_D14,
                                 GLU_dox_v_MUT_LMNA_D14 = GLUT_MUT__D14 - GLUT_GFP_DOX_D14,
                                 GLU_dox_v_MUT_LMNA_DOX_D14 = GLUT_MUT_DOX_D14 - GLUT_GFP_DOX_D14,
                                  # Glut vs Abdo - 
                                 Glut_vs_Abdo =  (GLUT_GFP__D0 + GLUT_WT__D0 +
                                                GLUT_MUT__D0 + GLUT_GFP_DOX_D0 +
                                                GLUT_WT_DOX_D0 + GLUT_MUT_DOX_D0 +
                                                GLUT_GFP__D7 + GLUT_WT__D7 + 
                                                GLUT_MUT__D7 + GLUT_GFP_DOX_D7 +
                                                GLUT_WT_DOX_D7 + GLUT_MUT_DOX_D7 +
                                                GLUT_GFP__D14 + GLUT_WT__D14 +
                                                GLUT_MUT__D14 + GLUT_GFP_DOX_D14 +
                                                GLUT_WT_DOX_D14 + GLUT_MUT_DOX_D14 +
                                                GLUT_GFP__D0 + GLUT_WT__D0 +
                                                GLUT_MUT__D0 + GLUT_GFP_DOX_D0 +
                                                GLUT_WT_DOX_D0 + GLUT_MUT_DOX_D0 +
                                                GLUT_GFP__D7 + GLUT_WT__D7 +
                                                GLUT_MUT__D7 + GLUT_GFP_DOX_D7 +
                                                GLUT_WT_DOX_D7 + GLUT_MUT_DOX_D7 +
                                                GLUT_GFP__D14 + GLUT_WT__D14 +
                                                GLUT_MUT__D14 + GLUT_GFP_DOX_D14 +
                                                GLUT_WT_DOX_D14 + GLUT_MUT_DOX_D14 +
                                                GLUT_GFP__D0 + GLUT_WT__D0 +
                                                GLUT_MUT__D0 + GLUT_GFP_DOX_D0 +
                                                GLUT_WT_DOX_D0 + GLUT_MUT_DOX_D0 +
                                                GLUT_GFP__D7 + GLUT_WT__D7 +
                                                GLUT_MUT__D7 + GLUT_GFP_DOX_D7 + 
                                                GLUT_WT_DOX_D7 + GLUT_MUT_DOX_D7 +
                                                GLUT_GFP__D14 + GLUT_WT__D14 + 
                                                GLUT_MUT__D14 + GLUT_GFP_DOX_D14 + 
                                                GLUT_WT_DOX_D14 + GLUT_MUT_DOX_D14 +
                                                GLUT_GFP__D0 + GLUT_WT__D0 +
                                                GLUT_MUT__D0 + GLUT_GFP_DOX_D0 +
                                                GLUT_WT_DOX_D0 + GLUT_MUT_DOX_D0 +
                                                GLUT_GFP__D0 + GLUT_WT__D0 +
                                                GLUT_MUT__D0 + GLUT_GFP_DOX_D0 +
                                                GLUT_WT_DOX_D0 + GLUT_MUT_DOX_D0 +
                                                GLUT_GFP__D0 + GLUT_WT__D0 +
                                                GLUT_MUT__D0 + GLUT_GFP_DOX_D0 +
                                                GLUT_WT_DOX_D0 + GLUT_MUT_DOX_D0)/72 -
                                               (ABDO_GFP__D0 + ABDO_WT__D0 +
                                                ABDO_MUT__D0 + ABDO_GFP_DOX_D0 +
                                                ABDO_WT_DOX_D0 + ABDO_MUT_DOX_D0 +
                                                ABDO_GFP__D7 + ABDO_WT__D7 + 
                                                ABDO_MUT__D7 + ABDO_GFP_DOX_D7 +
                                                ABDO_WT_DOX_D7 + ABDO_MUT_DOX_D7 +
                                                ABDO_GFP__D14 + ABDO_WT__D14 +
                                                ABDO_MUT__D14 + ABDO_GFP_DOX_D14 +
                                                ABDO_WT_DOX_D14 + ABDO_MUT_DOX_D14 +
                                                ABDO_GFP__D0 + ABDO_WT__D0 +
                                                ABDO_MUT__D0 + ABDO_GFP_DOX_D0 +
                                                ABDO_WT_DOX_D0 + ABDO_MUT_DOX_D0 +
                                                ABDO_GFP__D7 + ABDO_WT__D7 +
                                                ABDO_MUT__D7 + ABDO_GFP_DOX_D7 +
                                                ABDO_WT_DOX_D7 + ABDO_MUT_DOX_D7 +
                                                ABDO_GFP__D14 + ABDO_WT__D14 +
                                                ABDO_MUT__D14 + ABDO_GFP_DOX_D14 +
                                                ABDO_WT_DOX_D14 + ABDO_MUT_DOX_D14 +
                                                ABDO_GFP__D0 + ABDO_WT__D0 +
                                                ABDO_MUT__D0 + ABDO_GFP_DOX_D0 +
                                                ABDO_WT_DOX_D0 + ABDO_MUT_DOX_D0 +
                                                ABDO_GFP__D7 + ABDO_WT__D7 +
                                                ABDO_MUT__D7 + ABDO_GFP_DOX_D7 + 
                                                ABDO_WT_DOX_D7 + ABDO_MUT_DOX_D7 +
                                                ABDO_GFP__D14 + ABDO_WT__D14 + 
                                                ABDO_MUT__D14 + ABDO_GFP_DOX_D14 + 
                                                ABDO_WT_DOX_D14 + ABDO_MUT_DOX_D14 +
                                                ABDO_GFP__D0 + ABDO_WT__D0 +
                                                ABDO_MUT__D0 + ABDO_GFP_DOX_D0 +
                                                ABDO_WT_DOX_D0 + ABDO_MUT_DOX_D0 +
                                                ABDO_GFP__D0 + ABDO_WT__D0 +
                                                ABDO_MUT__D0 + ABDO_GFP_DOX_D0 +
                                                ABDO_WT_DOX_D0 + ABDO_MUT_DOX_D0 +
                                                ABDO_GFP__D0 + ABDO_WT__D0 +
                                                ABDO_MUT__D0 + ABDO_GFP_DOX_D0 +
                                                ABDO_WT_DOX_D0 + ABDO_MUT_DOX_D0)/72,
                                 # Glut vs Abdo Mutants Day 0
                                 Day0_GlutMut_vs_AbdoMut = (GLUT_MUT__D0 + GLUT_MUT_DOX_D0)/2 -
                                                           (ABDO_MUT__D0 + ABDO_MUT_DOX_D0)/2,
                                 # Glut vs Abdo Mutants Day 7
                                 Day7_GlutMut_vs_AbdoMut = (GLUT_MUT__D7 + GLUT_MUT_DOX_D7)/2 -
                                                           (ABDO_MUT__D7 + ABDO_MUT_DOX_D7)/2,
                                 # Glut vs Abdo Mutants Day 14
                                 Day14_GlutMut_vs_AbdoMut = (GLUT_MUT__D14 + GLUT_MUT_DOX_D14)/2 -
                                                           (ABDO_MUT__D14 + ABDO_MUT_DOX_D14)/2,
                                 # Glut vs Abdo Wild Type Day 0
                                 Day0_GlutWT_vs_AbdoWT = (GLUT_WT__D0 + GLUT_WT_DOX_D0)/2 -
                                                         (ABDO_WT__D0 + ABDO_WT_DOX_D0)/2,
                                 # Glut vs Abdo Wild Type Day 7
                                 Day7_GlutWT_vs_AbdoWT = (GLUT_WT__D7 + GLUT_WT_DOX_D7)/2 -
                                                         (ABDO_WT__D7 + ABDO_WT_DOX_D7)/2,
                                 # Glut vs Abdo Wild Type Day 14
                                 Day14_GlutWT_vs_AbdoWT = (GLUT_WT__D14 + GLUT_WT_DOX_D14)/2 -
                                                          (ABDO_WT__D14 + ABDO_WT_DOX_D14)/2,
                                 # Glut vs Abdo GFP Day 0
                                 Day0_GlutGFP_vs_AbdoGFP = (GLUT_GFP__D0 + GLUT_GFP_DOX_D0)/2 -
                                                           (ABDO_GFP__D0 + ABDO_GFP_DOX_D0)/2,
                                 # Glut vs Abdo GFP Day 7
                                 Day7_GlutGFP_vs_AbdoGFP = (GLUT_GFP__D7 + GLUT_GFP_DOX_D7)/2 -
                                                           (ABDO_GFP__D7 + ABDO_GFP_DOX_D7)/2,
                                 # Glut vs Abdo GFP Day 14
                                 Day14_GlutGFP_vs_AbdoGFP = (GLUT_GFP__D14 + GLUT_GFP_DOX_D14)/2 -
                                                            (ABDO_GFP__D14 + ABDO_GFP_DOX_D14)/2,
                                 # The End
                                 levels = design) # Using groups available in design

# Compute estimated coefficients and standard errors for a given set of contrasts.
contrast.fits <- contrasts.fit(fit, contrast.matrix)
# Compute moderated t-statistics, moderated F-statistic, and log-odds of differential expression 
# by empirical Bayes moderation of the standard errors towards a global value.
ebFit <- eBayes(contrast.fits, 
                robust = TRUE) # Test using linear model robust against outliers
# Decide which tests were significant based on selected statistical thresholds
results <- decideTests(ebFit, 
                       method="separate", #Method for calculating adjusted p value: per transcriptome
                       adjust.method="BH", 
                       p.value=pval_threshold, 
                       lfc=lfc_threshold)
# Summaraising the number of up-regulated, down-regulated, or non-significant genes
DEG.Numbers <- summary(results) %>% 
               as.data.frame.matrix() %>% 
               as_tibble(rownames = "Direction")
# Keeping summary of only significantly up- or down-regulated genes
DEG.Numbers <- DEG.Numbers[DEG.Numbers$Direction == "Down" | 
                           DEG.Numbers$Direction == "Up",]
```

Looking at DEG.Numbers will show us some numbers about DEGs from different comparisons. This is nice but it's hard to get a general perspective of these results this way. An easier way is to plot them, which is what we will do in the next chunk. Firstly changing the results summary into long format and then plotting a bar plot using ggplot. 

```{r}
# For more plotting we want to have data in long format.
DEG.Numbers.long <- 
  pivot_longer(DEG.Numbers, # dataframe to be pivoted
  cols = ABD_GFP_doxEffect_D0:Day14_GlutGFP_vs_AbdoGFP, # column names to be stored as a SINGLE variable
  names_to = "contrast", # name of that new variable (column)
  values_to = "DEGs") %>% unique()# name of new variable (column) storing all the val

# We set their up- or down-regulation status as a factor, meaning they are seen like two groups
# and we set the up group as coming before the down one, so they show up in this order on the plot.
DEG.Numbers.long$Direction <- 
  factor(DEG.Numbers.long$Direction, 
         levels = c("Up","Down"))

LMNA.Bars.Plot <- 
  ggplot(DEG.Numbers.long, 
         aes(x = contrast, y=DEGs, fill = Direction)) +
    geom_bar(stat="identity", 
             colour="black", 
             width=0.7, 
             size=1) +
    theme_classic()+ 
    coord_cartesian(ylim = c(0,4000)) +
    labs(y = "Number of DE Genes", x = "Contrast") +
    theme(axis.title = element_text(color="Black", 
                                    size=14, 
                                    face=3)) +
    theme(axis.title = element_text(color="Black", 
                                    size=14, 
                                    face=2),
          axis.line = element_line(size = 1, 
                                   colour = "Black", 
                                   linetype=1),
          axis.text = element_text(angle = 0, 
                                   color="Black", 
                                   size=12, 
                                   face=2)) +
    theme(legend.title=element_blank())+
    theme(panel.background = element_rect(fill = "transparent"), # bg of the panel
    plot.background = element_rect(fill = "transparent", 
                                   color = NA), # bg of the plot
    panel.grid.major = element_blank(), # get rid of major grid
    panel.grid.minor = element_blank(), # get rid of minor grid
    legend.background = element_rect(fill = "transparent", 
                                     colour = "transparent"), # get rid of legend bg
    legend.box.background = element_rect(fill = "transparent", 
                                         colour = "transparent")) + 
    theme(legend.position=c(0.3,0.9), 
          legend.key.size = unit(0.6, 'cm')) +
#    scale_x_discrete(labels=c("Male",
#                              "Male: Apple",
#                              "Male: Pear",
#                              "Female",
#                              "Female: Apple",
#                              "Female: Pear")) +
#    scale_y_continuous(breaks = scales::pretty_breaks(n = 10))+
    scale_fill_manual(values=c(alpha("#68e807", alpha = 1),
                               alpha("#6A0DAD", alpha = 1)), #003300 #c("#FFA630","#0474BA")
                      labels=c("Up-Regulated",
                               "Down-Regulated")) + 
 # geom_text(data = Up.down.DEGs, 
#            stat = 'identity', 
#            aes(label=DEGs), 
#            position = position_stack(vjust = .5), 
#            size=2.5) +
   theme_classic()+ 
#  labs(y = "Number of Expressed Genes", 
#       x = NULL) + 
  theme(panel.background = element_rect(fill = "transparent"),  
        panel.border = element_rect(colour = "black", 
                                    fill=NA, 
                                    size=1),
        plot.background = element_rect(fill = "transparent", 
                                       color = NA),
        panel.grid.major = element_blank(), 
        panel.grid.minor = element_blank(), 
        legend.background = element_rect(fill = "transparent", 
                                         colour = "transparent"), 
        legend.box.background = element_rect(fill = "transparent", 
                                             colour = "transparent"),
        legend.key = element_rect(fill= "transparent", 
                                  colour = "transparent"),
        axis.title = element_text(color="Black", 
                                  size=13, 
                                  face=0),
        axis.line = element_line(size = 1, 
                                 colour = "Black", 
                                 linetype=1), 
        axis.text.x = element_text(angle = 45, 
                                   color="Black", 
                                   size=8, 
                                   face=0, 
                                   vjust = 1, 
                                   hjust = 1),     
        axis.text.y = element_text(angle = 0, 
                                   color="Black", 
                                   size=8, 
                                   face=0),
        legend.title=element_blank(),
        legend.text = element_text(colour="Black", 
                                   size = 5, 
                                   face = 0),  
        legend.position="top", 
        legend.direction = "horizontal", 
        legend.key.size = unit(0.4, 'cm')) + 
        scale_y_continuous(breaks = scales::pretty_breaks(n = 5)) +
  coord_flip()

ggsave(LMNA.Bars.Plot, 
       filename = "F:/LMNA_RNAseq_KP/results/LMNA.Bars.Plot.png",  
       bg = "transparent", 
       width = 5, 
       height = 7)
```

This plot gives us a birds-eye-view of the number of differentially expressed genes across all of our comparisons. However, it doesn't tell us which genes are the differentially expressed ones. To get this level of resolution, we need to pull out the testing statistics for the whole transcriptome for each individual comparison we want to explore. You can do this using another limma function called topTable, as shown below.

```{r}
### Results: Gluteal vs Abdominal
myTopHits.depot <- 
  topTable(ebFit, # All of our fitted models
           adjust ="BH", # Adjusted p value method
           coef="Glut_vs_Abdo", # Comparison we want the results for
           number=40000, # Number of genes we want to pull out: 40000 is more than the number of expressed ones, i.e. all of them.
           sort.by="none") # can choose to sort by p value or something else. I prefer not to so they always come out in the same order.

myTopHits.depot <- 
  myTopHits.depot %>% 
  mutate(Significance = # Use mutate to add another column called Significance classifying genes based on our thresholds.
           ifelse(logFC >= lfc_threshold & 
                    adj.P.Val < pval_threshold,
                    "Significantly Up-Regulated",
           ifelse(logFC <= lfc_threshold & 
                    adj.P.Val < pval_threshold, 
                    "Significantly Down-Regulated",
                    "Non-Significant")))

# Finally we make it a dataframe and make significance a factor with a certain order, largely for plotting purposes.
myTopHits.depot.df <- myTopHits.depot %>% as_tibble(rownames = "geneID")
myTopHits.depot.df$Significance <- 
  factor(myTopHits.depot.df$Significance, 
         levels = c("Non-Significant",
                    "Significantly Down-Regulated",
                    "Significantly Up-Regulated"))

```

Now you have a bunch of tables (i.e. dataframes) showing all the tested genes and their test statistics for a given comparison. You can more easily explore this by eye by using the View(resultsfile) function, which will allow you to scroll and sort and order and so on like in excel. However, it's still only text. Visuals are always better. A common way to visualise differential expression results is using a volcano plot. These plots show the change in expression, and the statistical significance of that change in expression, for every single gene in the transcriptome. They are called volcano plots because they look like volcanos due to most genes having little or no change in expression with very low statistical significance, which branches out to the sides as expression changes and statistical significance increase. We can plot these using ggplot, but we can also plot them interactively using glimma again. This is what we will do in the chunk below.

```{r}
Volcano_Glimma_GLU_GFP_doxEffect_D0 <-
  glimmaVolcano(ebFit[, "GLU_GFP_doxEffect_D0"], # Select only the column called GLU_GFP_doxEffect_D0
                dge = myDGEList.filtered.norm, # Providing our clean DGEList object of counts
                transform.counts = "logcpm", # transform them into log2cpm
                #counts = log2.cpm.filtered.norm,
                groups = targets$condition, # specify which conditions samples in DGEList belong to
                width=920, height=920) # Default is 920
```

Using glimma to explore volcano plots, you can look at the overall trend in differential expression for a given comparison, click on particular genes of interest to see their expression profile across your sample groups, or search and explore all of the results in the table below. At this point we have theoretically generated all of the differential expression results we need to start asking more precise and informative questions about the experiment. This is where it takes a lot more cunning and custom-coding to start getting the answers we want. 