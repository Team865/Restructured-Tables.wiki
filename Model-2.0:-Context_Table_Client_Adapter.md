The goals of this newly proposed model is to improve upon _[Model 1.0: Dataset-Views-Script](Model 1.0: The Dataset_Views_Script Pattern)_ by:
1. Generify the definitions of the data structure
2. Define better indexing and merging operations
3. Create more maintainable file structures
4. Better integrate data from other teams and sources. e.g. The Blue Alliance
5. Hide implementation details from the definition e.g. the Working Directory, Configuration Files

## Table of Contents
1. [Core Concepts](#core-concepts)
   1. [Context](#context)
   2. [Table](#table)
   3. [Client](#client)
   4. [Adapter](#adapter)

## Core Concepts

### Context
The _Context_ of a set of data is the scope and state in which the data is relevant for a specific analysis. For example, to find out how some teams are performing at a specific event, the context would be that event, whereas to find out how they performed in the entire season, the context would be the year. Contexts can be defined by many metrics (there is a list below). For example, they could be analyzing a district, an alliance, a set of scouts, etc. A Context will always have a _Data Source_, a _Version_, and a delegated _Adapter_, which are the key to integrating different sets of data

### Table
Tables are used to represent specific entities of data that are part of a Context. A Table is structured as a 2 dimensional data frame with column headers but no specific row index, where the order of both is irrelevant. A Context contains a set of Tables, each with a distinct row type and set of columns (i.e. data points). For example, in the Context of a specific FRC event, there may be a Table for each match in the event, a Table for each team's stats in the event, a Table for each person who was scouting, and a Table for each entry of data (e.g. team per scout per match)

### Client
### Adapter
