# MDDL: The Math Data Description Language and MathHub data hosting. 

The MDDL allows mathematical data set creators to describe the meaning of mathematical objects in a data set and their database encoding declaratively and then generate data tables, user interfaces, and update facilities from them. MDDL uses 
- **object theories** that specify the mathematical types of objects
- **data base theories** that specify database types, 
- **codecs** (encoders/decode pairs) that mediate between them, and finally
- **schema theories** that bind all of them together, and provide metadata-based hints for infrastruture generation. 

All of these are regular flexiformal theories, that can make use of the existing MathHub libraries. Consequently, a **mathematical data colletion** consists of a [[MathHub Library|libraries]] with 
- **MDDL archives** (usually called _DS_`-mddl`, where _DS_ is the name of the respective data set in the collection) for the schema theories
- **VT archives** _DS_`-vt` for the virtual theories generated from _DS_`-mddl`.  
 