The goals of this new model is to improve upon _[Model 1.0: Dataset-Views-Script](Model 1.0: The Dataset_Views_Script Pattern)_ by:
1. Generify the definitions of the data structure
2. Define better indexing operations
3. Define better merging operations
4. Create more maintainable file structures
5. Better integrate data from other teams as well as The Blue Alliance

The core concepts here are the Context, Table, Client, and Adapter

### Context
The _Context_ of a set of data is the scope and state in which the data is relevant for a specific analysis. For example, to find out how some teams are performing at a specific event, the context would be that event, whereas to find out how they performed in the entire season, the context would be the year. Contexts can be defined by many metrics (there is a list below). For example, they could be analyzing a district, an alliance, a set of scouts, etc. A Context will always have a _Data Source_, a _Version_, and a delegated _Adapter_ to convert between different formats of the data

### Table
Tables are used to represent specific 