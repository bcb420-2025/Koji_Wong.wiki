# Bioinfo Basics

- estimated completion: 2 hours
- number of hours worked: []
- datetime started: 12:55 Jan 20
- datetime ended:

## Task 1
- [x] read introductory notes on abstractions
- [ ] design abstraction

## Abstractions reading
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
