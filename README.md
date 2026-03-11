# Exchange Student Management System Database

**THIS IS A GROUP PROJECT**

This database system is designed to manage international student exchange programs, academic curricula, and course equivalencies within a university environment. It ensures data integrity and automates administrative rules through complex constraints and procedural triggers.

## Core Features
- **Academic Hierarchy**: Manages structures across University, Department, Instructor, and Section levels.
- **Curriculum Management**: Tracks course objectives, ECTS credits, prerequisites, and learning outcomes.
- **Exchange Administration**: Handles student applications (`E_CANDIDATE`) and tracks departmental origins.
- **Course Equivalency**: Facilitates the matching of host and home courses, including language and credit difference calculations.
- **Automated Logic**: Utilizes PL/pgSQL triggers to maintain business rules without manual intervention.

## Database Schema Highlights
- **UNIVERSITY & DEPARTMENT**: The foundation of the institutional data.
- **COURSE & CURRICULUM**: Detailed academic mapping including mandatory/elective types and textbook references.
- **ASSESSMENT & COMPONENT**: Granular breakdown of grading criteria (Term vs. End Term) with automated weight validation.
- **PREREQUISITE & EQUIVALENCY**: Relational tables to manage academic pathways and international credit transfers.

## Implemented Business Logic (Triggers)
- **Mobility Rule Enforcement**: Prevents students from applying to departments located in their own home country to ensure true international exchange.
- **Dynamic ECTS Updates**: Automatically recalculates the total ECTS of a Curriculum whenever courses are added, removed, or updated.
- **Weight Limit Validation**: Ensures that the sum of component weights for any assessment type does not exceed 100%.
- **Equivalency Calculations**: Automatically determines if languages match between two courses and computes the absolute ECTS difference during the mapping process.
- **Self-Reference Prevention**: Guarantees data integrity by blocking a course from being its own prerequisite or its own equivalent.

## Setup Instructions
1. Execute `create.sql` to generate the table structures and primary/foreign key relationships.
2. Execute `triggers.sql` to load the PL/pgSQL functions and bind them to the respective table events.