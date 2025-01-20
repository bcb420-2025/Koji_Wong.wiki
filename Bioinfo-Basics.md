# Bioinfo Basics


## Abstractions
- estimated completion: 2 hours
- number of hours worked: 35 min
- datetime started: 12:55 Jan 20
- datetime ended: 13:30 Jan 20

### Task 1
- [x] read introductory notes on abstractions
- [x] design abstraction, what data would you store

### Abstractions reading
- abstracting biology: making concepts that map biological info meaningfully in a computer
- value of abstraction relies on ability to map computer stuff back to biology
- eg. tying a tie, what is important/essential and what can be left out? represented as finite walks on a triangular lattice. By representing in abstraction, was able to find 5 additional tie-knots to the original 4 (+250%)
- eg. Romeo and Juliet, Juliet claims Romeo's last name is not who he is, but he actually is a family member. Names matter
- stability of labels: identifiers are not stable over time, cross-references fail
- no best abstraction, many possible abstractions each serving purposes
- must remember we are working with computational *representations* rather than biological entities
- common problems of abstractions:
    - not rich enough to capture property of interest
    - ambiguous
    - not unique
- sequence is the most general abstraction of a gene or protein
- require a numerically controlled vocabulary, map number to item (eg. protons in element)
- identifiers: label must be unique to the item itself, calcium is not number 20 but has 20 protons, oxytocin does not have the sequence CYIQNCPLG but it is the peptide with that sequence
- synonym constrained vocabulary (CV): restrict synonym usage in a database with rules
- ontology: set of terms and relationships between them in a CV

### Designing an abstraction
- data to store:
    - transcription factor names
    - TF sequences (unique identifiers)
    - which TFs interact (eg. each TF in a row, column with list of interactors)
    - subcellular localization
    - does it activate or repress
- does not represent 3D model or physical relationship

## Storing Data
- estimated completion: 1 hour
- number of hours worked: 13 min
- datetime started: 13:30 Jan 20
- datetime ended: 13:43 Jan 20

### Task 2
- [x] read notes on storing data for bioinformatics

### Notes
- have to think about growth of projects, how to store data efficiently
- Spreadsheets
    - excel does not scale well and requires queries
    - may as well use efficient programming language
- R
    - can import data
    - store data in R
    - or connect to relational database
- SQL
    - much more scalable
    - handles concurrent requests (multiple users)
    - atomic, consistent, isolated, and durable (ACID)

### Task 3
- [ ] open RStudio and load ABC-units R project
- [ ] tools -> version control -> pull branches
- [ ] init()
- [ ] open BIN-Storing_data.R and follow instructions

## Bioinformatics Databases
- estimated completion: 15 min
- number of hours worked:
- datetime started: 
- datetime ended: 
