This is a growing catalogue of collections of mathematical objects (possibly in database form) and of lists of such collections.  The section on collections aims to contain the contents of the lists of collections.

The main contents of the catalogue are available as an overview table at [mathdb.mathhub.info](https://mathdb.mathhub.info/).  Collections and databases that are not yet entered in the overview table are listed in the section [Collections and Databases](CollectionsDatabases).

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
* [Number theory calculator sites/tables](http://www.numbertheory.org/ntw/N1.html)
* [Kluners-Malle number field database](http://galoisdb.math.upb.de/) (broken link?)

## <a name="Index">Index</a>

### [Database Requirements](#Requirements)

### [Catalogue](#Catalogue)

#### [Collections and Databases](#CollectionsDatabases)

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

*TODO*: findable, accessible, interoperable and reusable (FAIR)

# <a name="Catalogue">Catalogue</a>

[Go up](#Index) to index.

Databases and collections represent mathematical resources which contain structured information about a large (for some value of large) number of mathematical objects.  Resources which appear to have some sort of a software infrastructure (beyond, say, an html table) are collected in the databases section.  Simpler resources are collected in the collections section.  This categorisation is for now performed at a glance and it is possible that some resources will get recategorised.


## <a name="CollectionsDatabases">2. Collections and databases</a>

[Go up](#Index) to index.

This is a list of collections that are not yet included in the overview table (also work in progress), available at [mathdb.mathhub.info](https://mathdb.mathhub.info/).

#### 1. Parameters of Strongly Regular Graphs

https://www.win.tue.nl/~aeb/graphs/srg/srgtab.html

_Andries Brouwer_


#### 2. <a name="Conder">Lists</a> of regular maps, hypermaps and polytopes, trivalent symmetric graphs, and surface actions

https://www.math.auckland.ac.nz/~conder/

_Marston Conder_


#### 3. Several <a name="Potocnik">lists</a> of graphs of a prescribed symmetry type and valence, and some other combinatorial and algebraic structures

https://www.fmf.uni-lj.si/~potocnik/work.htm

_Primož Potočnik_


#### 4. Combinatorial <a name="Royle">Catalogues</a>

http://staffhome.ecm.uwa.edu.au/~00013890/data.html

_Gordon Royle_


#### 5. Combinatorial <a name="McKay">Data</a>

http://users.cecs.anu.edu.au/~bdm/data/

_Brendan McKay_


#### 6. Combinatorial Data

http://users.monash.edu.au/~iwanless/data/

_Ian Wanless_


#### 7. Some <a name="Jipsen">Lists</a> of finite Structures

http://www1.chapman.edu/~jipsen/finitestructures.html

_[Peter Jipsen](http://www1.chapman.edu/~jipsen)_


#### 8. Lists of finite lattices in four families stored in xz-compressed digraph6 format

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

Some additional features to consider for databases:  query API, license, ...

Sometimes it makes more sense to just generate objects on the fly.  Are there systems that partly store, partly generate on the fly? (Small Groups in GAP?)

## Fingerprints and related

Most collections contain mathematical objects (encoded in some way), each object typically has some extra data.  What is the nature of these data and how do the collection's authors refer to it (i.e. data, invariants, properties, some kind of fingerprints)?  In particular, if the collection uses fingerprints, what is their nature?

For fingerprinting resources, see the [papers](#Papers).

## Querying

What kind of querying does the collection support?  Do the queries only use the object data or do they look at the structure of encoded objects directly in some way?