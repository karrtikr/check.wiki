## Table of Contents

* [Basic Information](#basic-information)
* [Background work and Programming Skills](#personal-background)
* [The Project](#the-project)
* [Prototype and examples](#prototype)
* [Timeline (Tentative)](#timelinetentative)
* [Notes](#notes)
* [References](#references)

---
# About Me   

## Basic Information

**Name:** Kartik Raj<br/>
**University:** [Indian Institute of Technology, Kanpur](https://en.wikipedia.org/wiki/Indian_Institute_of_Technology_Kanpur)<br/>
**Major:** Computer Science and Engineering<br/>
**Email:** kartik.rajjj@gmail.com<br/>
**IRC:** karrtikr<br/>
**Github:** [karrtikr](https://www.github.com/karrtikr)<br/>
**Timezone:** IST (UTC +5:30)<br/>

## Background work and Programming Skills

I am a second year student of IIT Kanpur. I am pursuing a degree in **Computer Science and Engineering**. Mathematics has always been my favourite along with which I keep learning from diversified subjects. I prefer Ubuntu 15.04 as my primary work machine and Sublime text for development. Being proficient in C and Python I am skilled in Bash, Verilog, Octave, Sqlite and some other scripting languages.

I am familiar with the concept of version control and know how to use Git and Github.

Python has always been my first choice because of its flexible usability and designing. It has the ability to shrink lines of code to just one or two sentences. The experience of using C has always helped in taking python to the next level. What captures my interest in the featured project is I can lend a good amount of my expertise of python and data structure over here, as well as learn through the challenges to add it to my knowledge bank.

#The Project   
##The Aim and Motivation
ETE being a pure python library provides a swift way for people to use it because python doesn't need a compiler, so everything goes smoothly on the python interpreter. The basic motivation of this project is to develop the searching capabilities in ETE tree structures, in particular, the aim is to develop a new ETE module that allows search queries large collections of trees using regular-expression-like-queries. Permitting this would extend the applications of this framework and will enable users to perform complex queries specially in the Phylogenomics field.


##Ideas and Plan   

My work can be divided into 4 phases:

####Phase 1: Developing a vocabulary of patterns which permit regular-expression-like-queries

The syntax of the pattern should be a reasonable compromise between usability and functionality. Moreover, tree patterns should allow common operators and must have a basic language to permit user defined functions and filters. Keeping these things in mind, as of now I am proposing the following vocabulary to my patterns:

```
@ = target node
OR   || 
AND   &&
NOT   !
OPERATORS >= > < <= != == ~= IN
custom functions
@leaf
@size
@contains
function arguments = {}
```


####Phase 2: Implementing the search engine

The aim in this phase will to implement the most optimal way to find matches. As of my current work plan, the matcher used to search will be recursive, i.e matching for a particular node and its children in the tree with the pattern will be done recursively. Now few improvements that I plan to make in this are:

1. **Reducing number of recursive calls:** The main idea is to invoke heuristics improvements so that our matcher visits only the necessary nodes to find an optimal solution. One idea could be to scan the search pattern before checking it with the nodes, and if we know that certain conditions could never be met, we could omit such nodes. Another possibility could be to assign some sort of priority to each node if possible along with [A* algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm) and visit the nodes in that order. Instead of generating all possible solution branches, a heuristic selects branches more likely to produce outcomes than other branches. It is selective at each decision point, picking branches that are more likely to produce solutions, and thus reducing the number of recursive calls.

2. **Parallelisation:** Putting simply, by parellelisation I mean that is to match our pattern with several trees simultaneously. We would be converting set of sequential instructions into a multi-threaded instruction which would utilize multiple processors simultaneously enhancing the performance many-folds. Its implementation will greatly enhance performance to scan large collections of trees as the current database host millions of those.

3. **Algorithmic improvement:** Although I haven't really found an improvement as of now, there could be possibilities. For example, while checking each children node recursively I am permutating the childrens in my pattern, and the matching each permutation of my pattern with children nodes. Suppose if number of children are 'n', there are n! permutations to check for childrens of each node that is to matched. And if the tree is large, this could be slight of a problem.


####Phase 3: Developing a way to auto generate patterns from a bunch of real trees

Once we have developed our vocabulary of patterns, it would be nice to be able to automatically generate patterns from group of trees which would enable one to find more trees of its kind. I have elaborated my ideas into the following points:

* First we need to identify the attributes that make a bunch of trees distinguishable from the others. I plan to do this by encoding tree and node properties properly and then further use simple matching learning techniques to detect the attributes relevant to the purpose.

* One trivial algorithm to do so is, by considering each subset of our attributes. Each new subset is used to train a model, which is tested on a hold-out set. Counting the number of mistakes made on that hold-out set will give the error rate of the model and then we can choose the model with minimum error rate. Although this is computationally very intensive, but it will provide the best performing feature set for that particular type of model. I could use mathematical techniques such as principal components analysis, but as per my current knowledge, the resulting features after feature extraction has taken place are of a different sort than the original features and may not easily be interpretable, so we will have to discuss and see to it.

* One thing to note here is that the topology attribute is going to play a major role in deciding our pattern. We would want the topology to be the largest possible so our tree family for the pattern can be made more distinguishable. So, we could give our learning technique a head start by giving priority to largest possible topologies initially.

* Once those properties are detected, for instance, for a given collection of 20k trees, and a subclass of 100 trees, we would then learn and divide my collection of 20k trees into many groups by assigning a label to each tree(using clustering in unsupervised learning), and also have a rough pattern for each group.

* When we encounter a subclass(eg. of 100 trees), we would see in which groups it lies in, so that we can get the distinctive attributes of those 100 trees. If the trees lie in multiple groups, say 10 groups, the next thing we have to do in our algorithm is to first detect the "largest appropriate skeleton(topology) for our output pattern". We could use the rough pattern for each group to extract the final pattern. If our attributes doesn't fit appropriately to our skeleton, we will try the next most likely smaller skeleton for our bunch of trees.

The following prototype in combination with learning may help traversing to lower skeletons, although I need to construct the functionalities needed for the purpose:

```python
class PatternExtractor(Tree):
	...
	topology=self.get_topology([tree1,tree2,tree3])
	...
	def get_topology(self,*args):
		skeletons=[]
		for tree in args:
			skeleton=get_skeleton(tree)
			#get_skeleton returns the topology for the tree, for eg. ((,),) for ((A,B),C)
			skeletons.append(skeleton)
	        while """topology do not fit appropiately""":
	                topology=find_next_largest_possible_common_substring_ensuring_topological_structure(skeletons)
		return topology
```

This would serve as our default attributes as long as user forces other conditions. We would want to make this technique more flexible by letting the user decide for which set of attributes he wants to generate patterns. For instance: use only topology, topology+node distances, etc. The declarative prototype will be like,

```python
custom_attributes=[species,named_lineage]
pattern=extract_pattern([tree1,tree2,tree3],default=True,custom_attributes)
#default takes True if the basis of commonalities detected should include default attributes detected by our learning techniques, else False
```


####Phase 4: Developing a visualization framework to highlight tree matches and differences

For this phase, as of now I am planning to create a face-to-face representation of two trees, where matching of the partitions can be highlighted. 
regarding the visualization, I was thinking more on a face-to-face representation of two trees, where matching the partitions can be highlighted or, similarly, I layout that permits to highlight what parts of a tree pattern are found in a given tree... But this is an optional task.

####Common works

I have planned to develop the Python API based usage for my search ETE feature along with all of the phases. Additionally I'll be writing tests side by side. Solving all the bugs in the last is really a bad idea as compared to not letting them emerge. However, if any hiccups still persists, I'll try to solve them before merging the final work.

Like other ETE features, after API is ready, creating a command line tool is simple too. It just calls a function and then the process proceeds. In setup.py one can see something like entry_points which define the command line tool, it would be ete_search.py in our case. For instance, in case of visualisation part command will look something like:

```ete3 --show  --pattern TreePattern --target_tree MyTree.nw```

##Timeline(Tentative)   


**Community Bonding Period (April 22 - May 22)**

**Goal**: Community Bonding

* The principle focus in this period would be studying the ETE framework in detail, making notes on to which things I can further extend my search engine.

* I'll ask guidance from my mentor and exactly fix the syntax for my patterns so that I don't have much hesitation implementing it later.

* If possible, I would also start coding in this phase only, so that I get a head-start.

**Week 1 - Week 2 (23 May - 5 June)**

**Goal**: Developing the full vocabulary for my patterns

* I'll code to convert user's input string into a pattern that can be evaluated by the eval function used in the prototype.

* I'll start writing the documentation of my vocabulary for patterns along with the code.

**Week 3 - Week 4 (6 June - 19 June)**

**Goal**: Implementing the search engine

* I'll start first with implementing the basic search. I'll take [jaime's](https://github.com/jhcepas) [work](https://github.com/etetoolkit/treematcher) as my starting point.

* In this period, I'll try invoking some heuristic improvements.

* I'll also be testing my work side by side.

* I'll implement parellisation and other algorithm improvements if any.

* Fix bugs if any

**Week 5 - Week 7 (20 June - 10 July)**

**Goal**: Implementing the way to auto generate patterns

* Not less to say this will be not be a easy task and I will require some expertise and guidance.

* I'll ask guidance of my mentor and will learn more on matching learning and data mining.

**Mid term Evaluation**

* I'll will follow the steps as described in 'Phase 3' and would implement the improvements as directed by my mentor.

* I will writing my ETE module and all the tests side by side.

**Week 8 - Week 9 (11 July - 24 July)**

**Goal**: Developing the visualization framework

* I'll learn Qt4 drawing system in more detail.

* Will create the custom visualisation layout as described using ETE's rendering engine. 

**Week 10 - Week 11 (25 July - 8 August)**

**Goal**: Command line and API based usage

* I will develop the Python API based usage for my search ETE feature.

* After API is ready, I will be creating the command line tool for my feature.

* I will be completing any pending tasks, if any.

**Week 12 - Week 13 (8 August - 22 August)**

**Goal**: Software documentation & testing

* I will be completing the tests and documentation for every class and function I have implemented.

* Buffer period

* The final software will be hosted on github by the end of this period.

**Future Work -** Continue working over the developed ETE module forever. I'll love to see future implementations on it.

I'll be writing my notes through out the progress. Later on I'll write IPython notebook tutorials for the work I'll have done.

I would be able to devote 40 - 50 hours a week during the project, since I have no other big project devoted for the summer. My summer vacations start by 29 April and I'll not be engaged in vacations. My academic year would begin by July 23, however it won't be a issue as I won't have any tests or exams then.


### Notes

* I have no major commitments for this summer and I am positive that I will be able to contribute for about 40-50 hours a week for the project. I will try my best and would work hard to complete all my goals.

* I am very enthusiastic about my work being beneficial to other people in the open source community. I'll keep on seeing the work done by me and fixing issues if they emerge in future.



### References

* Cluster Analysis
https://en.wikipedia.org/wiki/Cluster_analysis
* Pattern Recognition
https://en.wikipedia.org/wiki/Pattern_recognition
* Project idea: http://obf.github.io/GSoC/ideas/#tree-searching-using-regular-expression-like-queries
* Source code: https://github.com/etetoolkit/ete
* Prototype: https://github.com/etetoolkit/treematcher