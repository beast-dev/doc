---
title: What's new in BEAST X 10.6?
keywords: beast, authors, developers
last_updated: July 10, 2024
tags: [getting-started]
sidebar: beast_sidebar
permalink: whats_new.html
toc: true
folder: beast
---

### This is an incomplete list of some of the new models, features and updates in BEAST X ({{ site.beast_version }})
         

: **Hamiltonian MC Skygrid** \| Description…

: **Hamiltonian MC relaxed clock** \| Description…

: **Mixed effects clock model** \|

: **Shrinkage local clock model** \|

: **Trait models** \|

: **Improved operator adaptation (power and some other tweaks)** \|

: **ThorneyBEAST** \|

: **Online inference** \|

: **Phylogenetic placement (using a distance matrix)** \|

: **Empirical trees** \| BEAST can ingest a set of trees previously constructed using BEAST and use them as an empirical distribution, sampling other models over these. This can be useful when investigating complex trait or phylogeographical models which could be expensive to run jointly with the sequence data. This option is also now available to select within BEAUti: [instructions here.](empirical_trees)  

: **Pattern compression** \| BEAST now has a feature to compress patterns that differ only from constant patterns by one or more ambiguity codes. For data that is not too diverse, constant patterns are the majority and by assigning 'ambiguously constant' sites to these a considerable reduction in the number of unique site patterns can be achieved. This is particularly usefl with 'noisy' data where the sequencing has produced complex patterns of ambiguity due to low coverage. This feature can be turned on using the `-pattern_compression ambiguous_constant` command-line option. The results will not be exactly the same as the default compression (we recommend using empirical, fixed, base frequencies for this) but considerable speed-ups can be gained for noisy data.    

: **Subtree leap/Constant height prune regraft** \| These are the default tree operators (move) in BEAST X. `Subtree leap` is an 'adaptable' tree move which can change topology and node heights simultaneously. The size of the move (how far a node moves in the tree) is adaptable to achieve a target acceptance rate. The `constant height prune regraft` moves a node 'horizontally' across the tree, maintaining the node height. 

: **Checkpointing** \|

: **Citations file** \|

: **BEAGLE 4 (integration with and requirement)** \|

: **TreeAnnotator** \| TreeAnnotator has had considerable speed improvements, in particular for processing large trees. It also has a new central tree generation algorithm to complement the `MCC` (maximum clade credibility) approach. The `HIPSTR` (highest independent posterior subtree reconstruction) constructs a tree from all the subtrees it finds in the posterior set of trees based on their frequency. This is a constructed tree (unlike the MCC which is the highest scoring observed tree) that tries to capture the most credible tree that ‘could’ have been sampled.

{% include links.html %}
