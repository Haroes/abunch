COLLECTION OF PURE DATA ABSTRACTIONS

Pd Patches made by Hans Roels www.hansroels.be

(Hopefully, I'll create a list of all the abstractions here...)

--HISTORY

Abunch started in 2008 and was part of a pedagogical project to teach eletronic music to teenagers and -a few years later- to students. In that period I created a coherent library of abstractions, documented all objects (with a help file) and restricted the possibilities and the GUI parameters, to ensure that the library could be used in a simple and straigthforward way. But gradually, I also started using abunch objects for my own performances and compositions. Around 2018 I had stopped teaching in the School of Arts. For my own artistic projects I started adding parameters, possibilities, hidden sends, etc. to the abunch objects. I also added new objects. So now this is a less coherent collection of Pd abstractions with an incomplete documentation...


--Old info (from my website https://hansroels.be/abunch-eng.htm )

Abunch is a collection of files in Pd (Pure Data) to record and play sounds, to play synthesizers and samplers, to use effects and a lot more. The Abunch objects can be easily used together and the position of faders, knobs and the names of sound files can be saved. If Pd and computer music is new for you or if you just want a handy set of (basic) audio objects in Pd, Abunch should be ideal.

To start using Abunch you should install the open source software Pure Data

----Download

You can download the most recent version (Feb. 2021) of the Abunch files here (unzip them and store them in one folder).

----Quick start with Abunch

The fastest way to get to know Abunch is to launch Pd (Pure Data), turn on the audio (click on 'compute audio') and to open the example files. All the example files are in the Abunch folder (that you downloaded) and begin with 'ex', for example 'ex1c-phaser.pd'.

Take care that only one main file in Abunch is opened. If you want to open 'ex1b.pd', close 'ex1a.pd' first.

If you right click on an object (Mac: ctrl + click) and choose 'help', a help file with more information about that object will be opened.

You can add a new object by choosing 'put' and 'object' in the main menu and typing the name of the desired object in the empty object. Moreover, every Abunch object has to have a space and an unique number, like 'reverb 1'.

----More info

There is an overview of all the Abunch objects on this page. This objects-eng.htm file is also in the Abunch folder (in the folder called 'doc').

A tutorial explaining the basics of Abunch and Pd step by step is here (pdf file). It is also included in the Abunch folder, in the folder called 'doc'. This tutorial is a bit old though...

A general description of Abunch (version 048) is here (pdf file).

Abunch works with the basic (vanilla) version of Pd starting from 0.40. No externals are needed.

My article “Abunch, a Tool to Teach Live Electronics in Pre-College Music Education” (Journal of Music, Technology and Education 5, no. 2, 2012) gives (pedagogical) background information on Abunch. On this page of my site you can find a short summary of this article.

You can find a paper (pdf) and a video on Abunch and the teaching of live electronic music on the website of the Linux Audio Conference 2010 .

Between 2008 and 2014 Abunch was partly realized with the support of the University College of Ghent (Faculty of Music).

Some Abunch objects are adaptations of existing files:

phaser : based on H15.phaser.pd by Miller Puckette (in the Pd doc files)
reverb : based on rev3~ .pd by Miller Puckette (in the Pd extra folder)
simple-pitchshift : based on G09.pitchshift.pd by Miller Puckette (in the Pd doc files)
old-vocoder : based on 5.vocoder.pd by Miller Puckette (in the Pd doc files)
al-disto : based on mbass v0.3 by Tristan Chambers
waves-add : based on 'wave-designer.pd' by Frank Barknecht
wa-synth : based on E07.evenodd.pd by Miller Puckette (in the Pd doc files)
spectrum : based on E01.spectrum.pd by Miller Puckette (in the Pd doc files)
analyse : based on sigmund~ by Miller Puckette (in the Pd extra folder)
