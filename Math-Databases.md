### Contents

The main contents of the catalogue are available as an overview table at [mathdb.mathhub.info](https://mathdb.mathhub.info/).

Collections and databases that are not yet entered in the overview table are listed in the section [TODO](#TODO).

### Call to action

If you have a collection or database that is not contained in a catalogue, let me know!

I will also be very grateful for any other comments you might have.

To do so, please open an [issue](https://github.com/MathHubInfo/Documentation/issues) with a label `math db`.
For other ways of contacting me, see [my FAU page](https://kwarc.info/people/kbercic/)

### <a name="TODO">TODO</a>

Possibly more could be found on [EUDAT](https://b2share.eudat.eu/).

There is also a relevant MathOverflow thread on [What are some early examples of creation of lists / catalogues of (particularly) combinatorial objects?](https://mathoverflow.net/questions/47044/what-are-some-early-examples-of-creation-of-lists-catalogues-of-particularly)

It would make sense to look at MathOverflow posts with keywords such as [database](https://mathoverflow.net/search?q=database).
* [Database of simplicial polytopes/spheres](https://mathoverflow.net/questions/218316/database-of-simplicial-polytopes-spheres?rq=1)

Unsorted resources:
* [Manifold atlas](http://www.map.mpim-bonn.mpg.de/Main_Page) (possibly contains a collection of manifolds?)
* [Number theory calculator sites/tables](http://www.numbertheory.org/ntw/N1.html)

## <a name="Index">Index</a>

### [Database Requirements](#Requirements)

### [Updated Requirements](#Requirements2)

### [Contents](#SurveyContents)

### [Collection features, classification](#Features)

### [FAIR Principles](#FAIR)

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

# <a name="Requirements2">Updated Requirements</a>

[Go up](#Index) to index.

This is a draft.

## FAIR

FAIR Requirement short-hand:
- **D**: deep,
- **F**, **A**, **I**, **R**: findable, accessible, interoperable, or reusable, 
- **n**: number of requirement within one of the FAIR categories,
- **M**, **D**: meta or dataset requirement,
- **n**: number of requirement within the current requirement.
These properties are adapted from [FAIR Principles](https://doi.org/10.1038/sdata.2016.18) and extended by corresponding deep (entry level) requirements.

### Findable

**F1M** The metadata have a globally unique and persistent identifier.

**F1D** The data have a globally unique and persistent identifier.

**F2** The dataset has rich metadata (as defined by *R*).

**F3** The metadata clearly and explicitly include the identifier of the data it describes.

**F4M** The metadata are registered or indexed in a searchable resource.

**F4D** The data are registered or indexed in a searchable resource.

**DF** Each object is assigned a unique and persistent identifier (within the dataset).

Note that **F1** and **F4** could be different for the metadata and the data.  A typical example would be where the metadata are in a paper format (indexed, searchable in one of the standard systems) and the dataset is hosted on a researcher's website (the website url is not considered to be persistent identifier, usually only indexed by a search engine).

### Accessible

**A1M** The metadata are retrievable by their identifier using a standardized communications protocol.

**A1M1** The protocol is free, open and universally implementable.

**A1M2** The protocol allows for an authentication and authorization procedure, where necessary.

**A1D** The data are retrievable by its identifier using a standardized communications protocol.

**A1D1** The protocol is free, open and universally implementable.

**A1D2** The protocol allows for an authentication and authorization procedure, where necessary.

**A2** Metadata are accessible, even when the data are no longer available.

**DA** Each datum is retrievable by its identifier using a standardized communications protocol.

**DA1** The protocol is free, open and universally implementable.

**DA2** The protocol allows for an authentication and authorization procedure, where necessary.

### Interoperable

**I1M** Metadata use a formal, accessible, shared, and broadly applicable language for knowledge representation.

**I1D** The data use a formal, accessible, shared, and broadly applicable language for knowledge representation.

**I2M** Metadata use vocabularies that follow FAIR principles.

**I2D** Data use vocabularies that follow FAIR principles.

**I3M** Metadata include qualified references to other metadata.

**I3D** Data include qualified references to other data.

**DI** The encodings are well documented.

### Reusable

**RM** Metadata are richly described with a plurality of accurate and relevant attributes.

**RM1** Metadata are released with a clear and accessible data usage license.

**RM2** Metadata are associated with data provenance.

**RM3** Metadata meet domain relevant community standards.

**RD** Data are richly described with a plurality of accurate and relevant attributes.

**RD1** Data are released with a clear and accessible data usage license.

**RD2** Data are associated with data provenance.

**RD3** Data meet domain relevant community standards.

## Other Requirements

1. 

# <a name="SurveyContents">Contents</a>

[Go up](#Index) to index.

## <a name="Other">Other Resources</a>

#### 1. Some <a name="Jipsen">Lists</a> of finite Structures

Generated by a script on-the-fly.

http://www1.chapman.edu/~jipsen/finitestructures.html

_[Peter Jipsen](http://www1.chapman.edu/~jipsen)_

## Lists

#### 1. Crowdsourcing project for the database of numbers of isomorphism types of finite groups

https://github.com/alex-konovalov/gnu/wiki/Mathematical-databases

collected by _[Alex Konovalov](https://github.com/alex-konovalov)_


#### 2. DiscreteZOO

https://github.com/DiscreteZOO/DiscreteZOO-overview/issues


#### 3. The Encyclopedia of Graphs

http://atlas.gregas.eu/sources


#### 4. House of Graphs

https://hog.grinvin.org/MetaDirectory.action


### Meta papers


#### 1. Fingerprint Databases for Theorems

https://sites.math.washington.edu/~billey/papers/fingerprints.pdf

_Sara Billey and Bridget Tenner_


#### 2. Semantic-aware Fingerprints of Symbolic Research Data

https://link.springer.com/content/pdf/10.1007%2F978-3-319-42432-3_51.pdf

_Hans-Gert Gräbe_


### Data in Software Packages


#### 1. Optional and standard databases for Magma
http://magma.maths.usyd.edu.au/magma/download/db/

#### 2. Overview of data libraries in GAP
http://www.gap-system.org/Datalib/datalib.html

#### 3. SageMath databases
http://doc.sagemath.org/html/en/reference/databases/index.html



# <a name="Features">Collection features, classification</a>

[Go up](#Index) to index.

Some additional features to consider for databases:  query API, license, ...

Sometimes it makes more sense to just generate objects on the fly.  Are there systems that partly store, partly generate on the fly? (Small Groups in GAP?)

## Fingerprints and related

Most collections contain mathematical objects (encoded in some way), each object typically has some extra data.  What is the nature of these data and how do the collection's authors refer to it (i.e. data, invariants, properties, some kind of fingerprints)?  In particular, if the collection uses fingerprints, what is their nature?

For fingerprinting resources, see the [papers](#Papers).

## Querying

What kind of querying does the collection support?  Do the queries only use the object data or do they look at the structure of encoded objects directly in some way?


# <a name="FAIR">FAIR Principles</a>

See _Turning FAIR into reality_, chapters 1.7, 8.

### Findable 

* F1. (meta)data are assigned a globally unique and persistent identifier 
* F2. data are described with rich metadata (defined by R1 below)
* F3. metadata clearly and explicitly include the identifier of the data it describes
* F4. (meta)data are registered or indexed in a searchable resource

Data are Findable when they are described by sufficiently rich metadata and registered or indexed in a searchable resource that is known and accessible to potential users. Additionally, a unique and persistent identifier should be assigned such that the data can be unequivocally referenced and cited in research communications. The identifier enables persistent linkages to be established between the data, metadata and other related materials in order to assist data discovery and reuse. Related materials may include the code or models necessary to use the data, research literature that provides further insights into the creation and interpretation of the data and other related information.

### Accessible

* A1. (meta)data are retrievable by their identifier using a standardized communications protocol
    1. the protocol is free, open and universally implementable
    1. the protocol allows for an authentication and authorization procedure, where necessary
* A2. metadata are accessible, even when the data are no longer available

Accessible data objects can be obtained by humans and machines upon appropriate authorisation and through a well-defined and universally implementable protocol. In other words, anyone with a computer and an Internet connection should be able to access at least the metadata. It is important to emphasise that Accessible in FAIR does not mean Open without constraint. Accessibility means that the human or machine is provided - through metadata - with the precise conditions by which the data are accessible13 and that the mechanisms and technical protocols for data access are implemented such that the data and/or metadata can be accessed and used at scale, by machines, across the web.

### Interoperable

* I1. (meta)data use a formal, accessible, shared, and broadly applicable language for knowledge representation
* I2. (meta)data uses vocabularies that follow FAIR principles
* I3. (meta)data include qualified references to other (meta)data

Interoperable data and metadata are described in the FAIR principles as those that use a formal, accessible, shared, and broadly applicable language for knowledge representation. They use vocabularies which themselves follow the FAIR principles, and they include qualified references to other data or metadata. What this describes is semantic interoperability. In other words, the data are described using normative and community recognised specifications, vocabularies and standards that determine the precise meaning of concepts and qualities that the data represent. It is this that allows the data to be ‘machine-actionable’ so that the values for a set of attributes can be scrutinised across a vast array of data sets in the sound knowledge that the attributes being measured or represented are indeed the same. Interoperability is an essential feature in the value and usability of data. It is not only semantics but also technical and legal interoperability. Technical interoperability means that the data and related information is encoded using a standard that can be read on all applicable systems. In FAIR, legal interoperability falls under the principle that data should be ‘Reusable’.

### Reusable

* R1. (meta)data are richly described with a plurality of accurate and relevant attributes
    1. (meta)data are released with a clear and accessible data usage license
    2. (meta)data are associated with data provenance
    3. (meta)data meet domain relevant community standards

For data to be Reusable, the FAIR principles reassert the need for rich metadata and documentation that meet relevant community standards and provide information about provenance. This covers reporting how data was created (e.g. survey protocols, experimental processes, information about sensor calibration and location) and information about data reduction or transformation processes to make data more usable, understandable or ‘science-ready’. As shown in the example of the DOBES case study (Fig. 3), open community-endorsed formats also play a key role in reusability. The ability of humans and machines to assess and select data on the basis of criteria relating to provenance information is essential to data reuse, especially at scale. Reusability also requires that the data be released with a ‘clear and accessible data usage license’: in other words, the conditions under which the data can be used should be transparent to both humans and machines.