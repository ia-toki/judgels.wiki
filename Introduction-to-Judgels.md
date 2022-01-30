## What is Judgels?

**Judgels** is a competitive programming contest platform. Using Judgels, we can:

- create programming problems with various types, set up test data, and test solutions.
- hold programming contests with various configurations.
- manage users with various authorizations, e.g. contest supervisors, contest managers.

## Microservices

Judgels consists of several microservices, each having a codename after a Greek archangel name.

- **Raphael** (Frontend Gate): serves the web frontend.
- **Jophiel** (User Gate): manages user accounts, authentication, and authorization.
- **Sandalphon** (Repository Gate): manages problems.
- **Uriel** (Competition Gate): manages contests.
- **Jerahmeel** (Training Gate): manages training and problem archives.
- **Gabriel** (Grader): grades submissions.

## Credit

This work is initiated based on an IOI 2014 paper: [Components and Architectural Design
of an Autograder System Family](http://www.ioinformatics.org/oi/pdf/v8_2014_69_80.pdf), written by Jordan Fernando and Inggriani Liem.