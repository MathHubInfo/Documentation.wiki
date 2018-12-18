This is a growing catalogue of collections of mathematical objects (possibly in database form) and of lists of such collections.  The section on collections aims to contain the contents of the lists of collections.

### Call to action

If you have a collection or database that is not contained in a catalogue, let me know!

I will also be very grateful for any other comments you might have.

To do so, please open an [issue](https://github.com/MathHubInfo/Documentation/issues) with a label `math db`.
For other ways of contacting me, see [my FAU page](https://kwarc.info/people/kbercic/)

### Further resources to consider

Possibly more could be found on [EUDAT](https://b2share.eudat.eu/).

There is also a relevant MathOverflow thread on [What are some early examples of creation of lists / catalogues of (particularly) combinatorial objects?](https://mathoverflow.net/questions/47044/what-are-some-early-examples-of-creation-of-lists-catalogues-of-particularly)

It would make sense to look at MathOverflow posts with keywords such as [database](https://mathoverflow.net/search?q=database).
* [Database of simplicial polytopes/spheres](https://mathoverflow.net/questions/218316/database-of-simplicial-polytopes-spheres?rq=1)

Unsorted resources:
* [Manifold atlas](http://www.map.mpim-bonn.mpg.de/Main_Page) (possibly contains a collection of manifolds?)

## <a name="Index">Index</a>

### [Database Requirements](#Requirements)

### [Catalogue](#Catalogue)

#### [Databases and related projects](#Databases)

#### [Collections](#Collections)

* [Collections of abstract polytopes](#AbstractPolytopes)
* [Collections of lattices](#Lattices)
* [Collections of graphs](#Graphs)
* [Other collections](#Other)
* [EUDAT](#EUDAT)

#### [Lists](Lists)

### [Collection features](#Features)

### [Survey related (other)](#Survey)

# <a name="Requirements">Database Requirements</a>

[Go up](#Index) to index.

In alphabetical order.

1. **Citable**  
The records in the database need to be citable.
1. **Coverage information**  
The database interfaces should make explicit the assumptions made by the system and collections as well as providing information on the completeness of the search results. For example for graphs:  _"the search results are complete for your search parameters up to order 511"_.
1. **Collaborative**  
The database should be collaborative. It needs to be easy for people to contribute and it must be possible for any data to find out who contributed it and when. In particular,
    1. adding a new collection should ideally be a declarative task as opposed to a programming one -- it should suffice to describe the structure of the collection,
    1. changes such as adding new kinds of objects, new collections, new properties, or updates to existing values need to be tracked by the database.
1. **Decentralised**  
The database should not rely on the existence of a central authority.  An entry in a local copy of the database should be easily distributable to other copies without any third-party intervention.
1. **Interoperable**  
Other systems (like databases and computer algebra systems) should be able to interact with the database. This involves having well defined APIs.
1. **Non-redundant**  
The objects should be stored up to isomorphism.
1. **Provenance**
In addition to the information on who and when produced the data, the database needs to provide information on how the data were obtained (algorithms used, software libraries, pipelines, etc.).
1. **Self-explaining**  
The database interfaces should make accessing definitions of concepts and further information easily available.
1. **Searchable**  
The database should have at least a basic search (filter) functionality for objects
1. **User-friendly**  
The database should provide suitable interfaces.  This means
    1. simple, intuitive and easily accessible interfaces for casual users (it should avoid exposing the casual user to low level interfaces, such as Python, SageMath, SQL, \ldots),
    1. making usage easy or easier for power users.


# <a name="Catalogue">Catalogue</a>

[Go up](#Index) to index.

The catalogue is split into three sections: databases, collections and lists of databases/collections.  Both databases and collections represent mathematical resources which contain structured information about a large (for some value of large) number of mathematical objects.  Resources which appear to have some sort of a software infrastructure (beyond, say, a html table) are collected in the databases section.  Simpler resources are collected in the collections section.  This categorisation is for now performed at a glance and it is possible that some resources will get recategorised.

An overview table (also work in progress) is available at [mathdb.mathhub.info](https://mathdb.mathhub.info/).


## <a name="Databases">1. Databases and related projects</a>

[Go up](#Index) to index.

### 1.1. List of databases

#### 1.1.1 ATLAS of Finite Group Representations (Version 3)

http://brauer.maths.qmul.ac.uk/Atlas/v3/spor/F22/

_Robert Wilson, Peter Walsh, Jonathan Tripp, Ibrahim Suleiman, Richard Parker, Simon Norton, Simon Nickerson, Steve Linton, John Bray, and Rachel Abbott_


#### 1.1.2. Database of Permutation Pattern Avoidance

https://math.depaul.edu/bridget/patterns.html

_Bridget Tenner_


#### 1.1.3. Encyclopedia of Graphs

http://atlas.gregas.eu/


#### 1.1.4. FindStat (The Combinatorial Statistic Finder)

http://www.findstat.org/

_[Contributors](http://www.findstat.org/Contributors)_


#### 1.1.5. The House of Graphs

https://hog.grinvin.org/


#### 1.1.6. LMFDB, the database of L-functions, modular forms, and related objects

http://www.lmfdb.org/

_The LMFDB Collaboration_


#### 1.1.7. The On-Line Encyclopedia of Integer Sequences

https://oeis.org/

Maintained by _The OEIS Foundation_ Inc


#### 1.1.8. QaoS - Querying Algebraic Objects System

http://qaos.math.tu-berlin.de/cgi-bin/qaos/query.scm

_Sebastian Freundt, Sebastian Pauli, and Robert Fraatz_


#### 1.1.9. Small Graph Database

https://jasongrout.org/graph_database

_Jason Grout_


#### 1.1.10. The SymbolicData Project

https://symbolicdata.github.io/


## <a name="Collections">2. Collections</a>

[Go up](#Index) to index.

### <a name="AbstractPolytopes">2.1. Collections of abstract polytopes</a>


#### 2.1.1. The Atlas of Abstract Regular Polytopes for Small Almost Simple Groups

http://homepages.ulb.ac.be/~dleemans/polytopes/index.html

_Laurence Vauthier and Dimitri Leemans_


#### 2.1.2. An Atlas of Chiral Polytopes for Small Almost Simple Groups

http://homepages.ulb.ac.be/~dleemans/CHIRAL/index.html

_Michael Hartley, Isabel Hubard and Dimitri Leemans_


#### 2.1.3. An Atlas of Small Regular Abstract Polytopes

http://www.abstract-polytopes.com/atlas/

_Michael Hartley_


#### 2.1.4. Polytopes Derived from Sporadic Simple Groups

http://www.dr-mikes-maths.com/sporpolys/

_Michael Hartley_


#### 2.1.5. Atlas of Small Chiral Polytopes

* http://www.abstract-polytopes.com/chiral/

_Michael Hartley, Isabel Hubard, and Dimitri Leemans_


### <a name="Lattices">2.2. Collections of lattices</a>


#### 2.2.1. An atlas of subgroup lattices of finite almost simple groups

http://homepages.ulb.ac.be/~dleemans/atlaslat/

_Thomas Connor and Dimitri Leemans_


#### 2.2.2. The unlabeled lattices on <=15 nodes

http://www.shsu.edu/mem037/Lattices.html

_Martin Malandro_


#### 2.2.3. Other lattice collections
1. Some [lists](#Jipsen) by Peter Jipsen


### <a name="Graphs">2.3. Collections of graphs</a>


#### 2.3.1. An Atlas of Graphs

a book by _Read and Wilson_


#### 2.3.2. A Census of edge-transitive tetravalent graphs
http://jan.ucc.nau.edu/~swilson/C4FullSite/index.html
_Steve Wilson and Primož Potočnik_


#### 2.3.3. Combinatorial Data: Simple k-Angulations and Planar Hypohamiltonian Graphs
http://www.jooyandeh.com/Combinatorics/Data/Default.aspx
_Reza Jooyandeh_


#### 2.3.4. A Database of Graphs in Combinatorica Format

http://www3.cs.stonybrook.edu/~skiena/combinatorica/graphs/

_Sriram Pemmaraju and Steven Skiena_


#### 2.3.5. Parameters of Strongly Regular Graphs

https://www.win.tue.nl/~aeb/graphs/srg/srgtab.html

_Andries Brouwer_


#### 2.3.6. Regular Graphs

http://www.mathe2.uni-bayreuth.de/markus/reggraphs.html

_Markus Meringer_


#### 2.3.7. Strongly Regular Graphs on at most 64 vertices

http://www.maths.gla.ac.uk/~es/srgraphs.php

_Ted Spence_


#### 2.3.8. Other graph collections
1. [Lists](#Conder) of symmetric graphs and semi-symmetric graphs by Marston Conder
2. [Lists](#McKay) of graphs by Brendan McKay
3. [Lists](#Potocnik) of graphs of a prescribed symmetry type and valence by Primož Potočnik
4. [Lists](#Royle) of graphs by Gordon Royle


### <a name="Other">2.4. Other collections</a>


#### 2.4.1. Atlas of primitive geometries of rank 2 for sporadic groups

https://data.adam-journal.eu/apg/

_Dimitri Leemans and Bernardo Rodrigues_


#### 2.4.2. Classification of association schemes with small vertices

http://math.shinshu-u.ac.jp/~hanaki/as/

_Izumi Miyamoto and Akihide Hanaki_


#### 2.4.3. Encyclopedia of Quadri-Figures

https://chrisvantienhoven.nl/mathematics/encyclopedia

_Chris van Tienhoven_


#### 2.4.4. <a name="Conder">Lists</a> of regular maps, hypermaps and polytopes, trivalent symmetric graphs, and surface actions

https://www.math.auckland.ac.nz/~conder/

_Marston Conder_


#### 2.4.5. Several <a name="Potocnik">lists</a> of graphs of a prescribed symmetry type and valence, and some other combinatorial and algebraic structures

https://www.fmf.uni-lj.si/~potocnik/work.htm

_Primož Potočnik_


#### 2.4.6. Combinatorial <a name="Royle">Catalogues</a>

http://staffhome.ecm.uwa.edu.au/~00013890/data.html

_Gordon Royle_


#### 2.4.7. Combinatorial <a name="McKay">Data</a>

http://users.cecs.anu.edu.au/~bdm/data/

_Brendan McKay_


#### 2.4.8. Combinatorial Data

http://users.monash.edu.au/~iwanless/data/

_Ian Wanless_


#### 2.4.9. A database of Galois polynomials

http://pari.math.u-bordeaux.fr/galpol/

_Bill Allombert and Igor Schein_. Group data taken from GAP and the SMALL GROUPS LIBRARY by _Hans Ulrich Besche, 
Bettina Eick, and Eamonn O'Brien_. 


#### 2.4.10. Some <a name="Jipsen">Lists</a> of finite Structures

http://www1.chapman.edu/~jipsen/finitestructures.html

_[Peter Jipsen](http://www1.chapman.edu/~jipsen)_


#### 2.4.11. The Knot Atlas

http://katlas.org/wiki/Main_Page

_wiki_


### <a name="EUDAT">2.5. EUDAT</a>


#### 2.5.1. Lists of finite lattices in four families stored in xz-compressed digraph6 format

1. Modular vertically indecomposable lattices up to 30 elements
2. Duals of semimodular vertically indecomposable lattices up to 25 elements
3. Graded vertically indecomposable lattices up to 20 elements. (For 21 elements see repositories for lattices with [2 coatoms](https://b2share.eudat.eu/records/dda62689eb724e9ea6a40b9cd280cfed) and [3...19 coatoms](https://b2share.eudat.eu/records/9fa46c3cc366477cb3894ea14a83f7de)).)
4. Duals of geometric lattices up to 34 elements

repository: https://b2share.eudat.eu/records/dbb096da4e364b5e9e37b982431f41de

_Jukka Kohonen_


## <a name="Lists">3. Lists of collections</a>

[Go up](#Index) to index.

### 3.1. Lists

#### 3.1.1. Crowdsourcing project for the database of numbers of isomorphism types of finite groups

https://github.com/alex-konovalov/gnu/wiki/Mathematical-databases

collected by _[Alex Konovalov](https://github.com/alex-konovalov)_


#### 3.1.2. DiscreteZOO

https://github.com/DiscreteZOO/DiscreteZOO-overview/issues


#### 3.1.3. The Encyclopedia of Graphs

http://atlas.gregas.eu/sources


#### 3.1.4. House of Graphs

https://hog.grinvin.org/MetaDirectory.action


### <a name="Papers">3.2. Meta papers</a>


#### 3.2.1. Fingerprint Databases for Theorems

https://sites.math.washington.edu/~billey/papers/fingerprints.pdf

_Sara Billey and Bridget Tenner_


#### 3.2.2. Semantic-aware Fingerprints of Symbolic Research Data

https://link.springer.com/content/pdf/10.1007%2F978-3-319-42432-3_51.pdf

_Hans-Gert Gräbe_


### 3.3. Data in Software Packages


#### 3.3.1. Optional and standard databases for Magma
http://magma.maths.usyd.edu.au/magma/download/db/

#### 3.3.2. Overview of data libraries in GAP
http://www.gap-system.org/Datalib/datalib.html



# <a name="Features">Collection features, classification</a>

[Go up](#Index) to index.

Some features to consider for databases:  query API, ...

## Fingerprints and related

Most collections contain mathematical objects (encoded in some way), each object typically has some extra data.  What is the nature of these data and how do the collection's authors refer to it (i.e. data, invariants, properties, some kind of fingerprints)?  In particular, if the collection uses fingerprints, what is their nature?

For fingerprinting resources, see the [papers](#Papers).

## Querying

What kind of querying does the collection support?  Do the queries only use the object data or do they look at the structure of encoded objects directly in some way?


# <a name="Survey">Survey related (other)</a>

## Interview questions

* Why do mathematicians construct of lists, catalogues, etc of mathematical objects?