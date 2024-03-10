This webpage is called a Wiki. It is a prominent feature of this website we are using, called gitHub. gitHub is a real hub for computational people and their programming activities. It allows you to host your programmes and the code that creates them as well as to interact with the people using 
them to help users resolve issues. The Wiki pages can act as detailed documentation for a given project and in this case also a tutorial. By following along, you can learn about how to analyse the RNA-sequencing data from this experiment and do it yourself. There will be lots of code provided (obviously), but please try to refrain from simply copying and pasting it into the command-line. The small change of writing it out yourself line by line will help you to think about what you are doing and why and will honestly make a big difference in how well you learn to analyse data like this in the future. With that said, let's dig in!

***

# Steps of this Pipeline:
When analysing RNA-sequencing data, often, but definitely for our purposes, the process can split into two phases, each (usually) in different places and with various sub-steps.

## Processing of _Heavy_ Sequencing Data Using High Performance Computing (HPC) Nodes (i.e. "Supercomputer")
0. Downloading the Data
1. Checking Data Integrity. 
2. Checking Raw Data Quality
3. Adapter Trimming and Quality Processing
4. Checking Trimmed Data Quality
5. Quantification of Transcript Isoform Expression

## Statistical Analysis of _Light_ Expression Data to Answer Specific Biological Questions (e.g. in RStudio)
1. Importing Expression Data
2. Data Wrangling
3. Normalisation
4. Analysis of Variance
5. Statistical Modelling
6. Exploration of Results


***

# Accessing ARC
Before we get started, here's a reminder of how to access one of the Oxford University HPCs, called ARC [Advanced Research Computing]. After installing and running MobaxTerm, you need to type the following into the command line:

```{bash}
<username>@login.arc.ox.ac.uk
```

Note that <this> is a standard convention in programming, where you are to substitute your own input. You are then required to enter your password. Note, you are now using a UNIX system (Linux operating system), where it is standard that your password does not actually show up as you type it. Go in blind. When you reach the other side, you will be in your "home" directory on the login node. This is a little space just for you in a little village of similar spaces for other users of the HPC. _Emphasis on **small!**_ This location is not appropriate for storing large data and definitely not for carrying out bulky analyses. In fact, not only can you get us (namely Fredrik!) in trouble for doing so, you can actually slow down or even break the HPC for everybody else using it... What you need to do is go to a space specifically designed for such things. Think of it as stepping out of a little cupboard through a similarly small door into a gigantic hall, where you can run around and play (almost) as much as you want. The following command is that door, and the $DATA directory is the gigantic hall. 

```{bash}
cd $DATA
```

You will now be in the hall and nearly ready to do some work. A few things first. "cd" is a command which means "change directory". A directory, if it wasn't obvious, is a place. You are always in a place on a UNIX system, and it's really important to remember where you are, because programming involves a lot a lot a lot of walking back and forth through doors like we just did. It's very easy to get lost. Another thing. As well as places there are "levels", just like on your normal PC. You can enter a folder ("directory", hereafter), and go "down" a level into a sub-directory, and down once again into a sub-sub-folder, etc. Of course, what's a directory or sub-directory or sub-sub directory is all _relative_. You can follow relative paths using . and .. commands. Here, . means "where I am now" and .. means "the directory above where I am now". Perhaps a little weird perhaps a little weird perhaps a little basic, but these (along with cd) will be the commands you use probably more than any other. So it's worth explaining them here. After cd and your . and .. commands, your next most commonly used command will be "ls", which means "list", and will show you all the stuff in the directory you're inside. Again, you need to rely on these because unlike your PC, there's no pictures of files and folders. Only a black screen and your code. Ok, moving on. When you change directory into $DATA you're in the big hall, but this is communal, and not where we are supposed to work. We have another big space specifically for your project. If you use your ls command you will see all the other spaces for other projects which, if you try to go in to, you will be blocked from doing so. To get into our space you enter the following command;

```{bash}
cd /data/ocdm-lmnamut-rnasec/
```

If you look what's in here (with ls), you'll see there's three directories. ocdm0351 is a space just for me. You will have your own "private" space. And LMNA_RNAseq_Analysis is a space I've made for us both. The reason is so that if I need to I can get involved in what you're doing, e.g. if you have issues. I made this directory myself. You can make directories using the mkdir ("make directory") command. One more thing to note about this before we get going. Now you're a programmer, _no more spaces. _. Spaces in directory names and files names will cause you a huge headache. A common practice is to use underscores instead, or full-stops, or hyphens. It depends a little on the context. Underscores or just spaceless words are safest. If you change into the LMNA_RNAseq_Analysis directory you can start analysing your data. 

# Downloading the Data
OK I lied. You're not working quite yet. For this step you can just read what I did, which is download the data. So usually this is pretty simple. You could do the following bit of code:

```{bash}
wget <URL_of_location_where_the_data_is_eg_sequencing_company_online_portal>
```

wget is a super handy linux function which essentially allows you to download something from the internet. One thing to note is that as a standard the thing being "wgot" will land in . and so it's important to _be_ where you want it to land before submitting the code, else it'll land somewhere random and this could be a problem if it's e.g. a terabyte of sequencing data. For instance, it might land in your home directory, and then we are in trouble. So I did this bit for us (a typically anxiety-inducing step in most pipelines). 

Here is how I did it. I started an "interactive" job on the HPC. You can think of this as stepping into an parallel realm, that looks just like the one we were just in (i.e. /data/ocdm-lmnamut-rnasec/), but now we have some super heavy strength and computer-cleverness behind us at our disporal. If you didn't do this, you would have the computer processing capabilities of basically a normal PC, and we would still be in the "normal" realm, properly termed "home". Confusingly, even our own little project space, we still share the same environment as everyone else. So if we start doing lots of work in there requiring lots of computational power, it clutters it up for everyone else. **This will get us in big trouble. ** So, if you're going to do something other than making and changing directories and other little processes, you need to run and interactive job and enter the supercomputing realm, or write a job submission script to post to the supercomputer. We will get to that below, and it is how we will do most of the analysis. Anyway, here's how I downloaded the data (note that code is read line-by-line, and a # stops anything that follows from being run, and is therefore often used for annotating and adding comments, like below). 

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

# Checking Data Integrity 
  
Now I think of it the WonkaVision analogy is really good. Because sometimes what happens during a remote download is that your files are smaller than they should be. That's the first thing you can do. Is to simply eyeball or otherwise check that the files are the size they were before you downloaded them. But luckily there's a much more rigorous and speedy way to check data integrity programmatically: using md5sum keys. The logic is like this. Every file (imagine a sequencing file of 1 million lines, each with 250 character strings of AGTCs i.e. reads) has a unique fingerprint. Before the download the perfectly legit file(s) will have such a fingerprint. If any change at all has occurred during the download, even a single A changing to a G, or something more drastic like the whole thing becoming corrupted nonsense, this fingerprint will be different. These fingerprints are md5sum scores. You can generate an md5sum score for a file by the following.

```{bash}
md5sum <yourfile>
```

This would output a long complex code to the screen. And this is what the sequencing company did before they sent the files, and they sent them along with all these codes (although usually they come altogether in a single text file). Handily, we can do the same on our side. And we then check that the codes we get are the same as the ones they provided. If so we are good to go. Here's how you do it. You move into the directory where the text fils with all their md5sum keys are stored. You can then check them all at once by running the md5sum checking command;

```{bash}
md5sum --check *.md5 >> md5sum.checks.txt
```

This is how you interpret this command (left to right). Execute the md5sum command in --check mode on any (*) file ending with ".md5", and iteratively output (>>) the result(s) into a new text file called md5sum.checks.txt (and this file will be saved in '.' - i.e. where you are now). The --check parameter is pretty helpful because it will run our md5sum command on each file, and after doing so check for the existing md5sum for each file (in .) and --check to see if they are the same or not. However, before we run this there is one very important lesson to learn. 

### What Did We Get?
Now that we have confirmed the data got to us safely, let's take a minute to appreciate what we have just gotten from them. We have a directory for our experiment. Inside it is another directory and a single html file. Don't bother looking at the html right now - not that you can on the HCP anyway (you have to transfer html and image files to your PC to look at them). But note it lists all your files and how many reads they each contain and their sequencing barcodes and that's about it. The directory we were just in contains md5sum files we just checked, with each one of course being associated with a sequencing file. For instance; 

```{bash}
143-BR6-GLUT-WT-DOX-D0_R1_001.fastq.gz 
```

You will know what these descriptions relate to more than me (hopefully). But here's some sequencing-related stuff we can tell about each. Each sample comes in a pair, with an R1 and an R2 set of reads (forward and reversed, for paired-end sequencing). They are in fastq format (see below). And they are compressed (in gzip format). This is pretty standard for sequencing data, which can end up taking up a lot of space very quickly, so thankfully most tools are quite happy handling them in their compressed format. If we want to we can decompress one and look at the top few lines by entering

```{bash}
gunzip 143-BR6-GLUT-WT-DOX-D0_R1_001.fastq.gz 
head 143-BR6-GLUT-WT-DOX-D0_R1_001.fastq # head shows the top 10 lines of its input file. You can change this number like so, head -n 15 <input>
```

