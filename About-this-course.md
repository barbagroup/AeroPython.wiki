(This page contains materials from the "About this course" section of the online course.)

# About MAE 6226

The George Washington University [MAE course catalog](http://bulletin.gwu.edu/courses/mae/) has the following entry for MAE 6226:

> **Aero/Hydrodynamics**. 3 Credits. Inviscid flows in two and three dimensions and irrotational flow theory; conformal mapping and applications. Helmoltz theorems and vorticity dynamics. Applications such as airfoil theory, finite wing theory, panel methods, instabilities, free surface flow.

That's a lot for one semester!

The pre-requisite is a first-year graduate course in Fluid Mechanics, including flow kinematics, irrotational flow and the concept of boundary layer. Each year, a few students at GW request and are granted an exception from the prereq, however. And, to be honest, many students have passed their fluids course but did not learn some fundamental concepts (like the difference between streamline, streakline and pathline, for example).

And, as you might know, university professors in the US have a fair amount of leeway in the design of their courses.

So as I prepared to design this course in 2014, I asked myself: **what is the _one thing_ that I would like all students to learn from a classical aerodynamics course?** After some reflection, the answer was: the principles of potential flows and panel-method solutions of aerodynamic flows.

Thus, the course builds—through a set of step-by-step lessons—the two-dimensional panel-method solution of flow around objects (like airfoils). We do this using computation as our instrument, from the beginning. Our lessons are written as Jupyter Notebooks, which are published openly on the [course GitHub repository](https://github.com/barbagroup/AeroPython).

## Course Aims

This course aims to provide a foundation in the classical theories of aerodynamics of ideal fluids, as they apply to aerospace engineering design, and competency in solution methods and understanding of their approximation power and sources of error.

## Learning Objectives

Students will ...

1. appreciate the approximations that are made to tackle aerodynamics for engineering purposes, and understand their limitations;
1. learn the classical use of potential-flow theory in aerodynamics;
1. implement computational solutions of potential flow with panel methods;
1. read and learn to summarize and critique literature of classical aerodynamics;
1. gain understanding of how mathematical analysis of ideal flows can be used for engineering design of real systems;
1. gain experience documenting and presenting the fruits of their study.

## Overview

This course consists of a set of Jupyter notebooks. The first three lessons will show you how we can construct models of potential flow around objects using the basic solutions of potential theory.

In the second section of the course (lessons 4, 5, and 6), you'll learn about one of the most important concepts in aerodynamics: **lift**. It turns out that aerodynamic lift is intimately related to circulation, so we need to start learning about the irrotational (potential) vortex. 

You should read the lessons, and at the same time you should **write your own version of the Python codes**, either in a clean Jupyter notebook or in a Python script. Experiment making changes to the parameters and observing the effect on the visualizations. 

And don't forget to work out the mathematics on your own handwritten notes!

***

# For GW students

This section provides additional information for those students registered for MAE 6226 at the George Washington University. It is not relevant to followers of this course from outside GW.

## Set up your GitHub account

If you've made it this far, you've already registered for this course in GW's OpenEdX system.  Thanks!

You will need also a [GitHub](https://github.com/) account to keep your own work synchronized between machines, and keep a full history of changes (and backup). Your instructor will ask you for your GitHub handle to check your work periodically.

**How to work on GitHub**

The idea is to keep all your files for the course under complete history tracking. If you work consistently every week (like you should), your progress will be evident via the "commits" on your GitHub repository.

Create a new repository for this class—you can call it "mae6226," for example. For every new class, or topic you are working on, you can create a new Jupyter notebook, and add this file to be tracked by git. For every incremental bit of work on this file, you will synchronize with your GitHub account via three commands: 

`git add <name of file>`

`git commit -m "commit message"`

`git push`

If you've previously made changes in another computer, and pushed them to GitHub, you will have to start by "pulling" those changes into the machine you're going to continue your work on—from your version-controlled directory for the course, use: 

`git pull`

## GW Jupyter Hub server

In Fall 2017, we worked with the GW Library Instructional Technology Laboratory to deploy Jupyter in cloud servers for you. You can access  from any browser at http://go.gwu.edu/jupyter  Just log in with your GW credentials and you're good to go!

This will bring up a file browser that will show the contents of your home directory on the server. Click on New, on the top right, and then select Python 3 at the bottom to create your first notebook.