# Data Design

This section provides a detailed overview of the data design, including the database schema, entity relationships, and security measures implemented to protect the data.

## Overview

The Portfolio API utilizes two main types of databases to store and manage data efficiently: MongoDB Atlas, a NoSQL database for storing portfolio information, and Pinecone Vector Database, a specialized database for managing vector data to enhance chatbot functionalities.

## Entities

### Persons

- **Description**: Contains information about the individual, including personal details and professional achievements.
- **Fields**:
  - `id`: Unique identifier for the individual.
  - `firstName`: The person’s first name.
  - `lastName`: The person’s last name.
  - `dateOfBirth`: The date the person was born.
  - `hobbies`: A list of hobbies the person engages in.
  - `shortBio`: A short biography of the person.
  - `Bio`: A full biography of the person.
  - `countryOfBirth`: The country where the person was born.
  - `countryOfResidence`: The country where the person resides.
  - `emailAddress`: The person’s email address.
  - `linkedInUrl`: The URL to the person’s LinkedIn profile.
  - `gitHubUrl`: The URL to the person’s GitHub profile.
  - `projectIds`: A list of project ids
  - `achievementIds`: A list of achievement ids
  - `experienceIds`: A list of experience ids
- **Relationships**:
  - One-to-Many with Projects, Experience, and Achievements.

### Projects

- **Description**: Represents projects the individual has worked on.
- **Fields**:
  - `id`: Unique identifier for the project.
  - `person_id`: Unique identifier for the person the project belongs to.
  - `description`: Detailed description of the project.
  - `skills`: Technologies used in the project.
  - `images`: URLs to images related to the project.
  - `url`: Link to the project, if available.
- **Relationships**:
  - Many-to-One with Profiles.

### Experience

- **Description**: Work experience records of the individual.
- **Fields**:
  - `id`: Unique identifier for the job experience.
  - `person_id`: Unique identifier for the person the experience belongs to.
  - `project_ids`: A list of project ids.
  - `company`: The company's name.
  - `job_title`: The title of the job.
  - `job_description`: Description of the job role.
  - `start_date`: The start date of the position.
  - `end_date`: The end date of the position, if applicable.
- **Relationships**:
  - Many-to-One with Persons and Projects.

### Achievements

- **Description**: Academic and professional achievements of the individual.
- **Fields**:
  - `id`: Unique identifier for the achievement.
  - `person_id`: Unique identifier for the person the achievement belongs to.
  - `Certificates`: Certificates earned by the individual.
  - `Degrees`: Academic degrees earned by the individual.
- **Relationships**:
  - Many-to-One with Profiles.

### Diagrams and Additional Components
## Data Classes UML 
![Data Classes drawio](https://github.com/JGVR/PortfolioApi/assets/54122915/820a4090-58f3-464f-97b4-e2a203efb25e)


## Collection Classes UML 
![Collection Classes - UML drawio](https://github.com/JGVR/PortfolioApi/assets/54122915/2e579a6b-5562-413e-ab38-321b251c56bd)

## Data Security

- Access to read and write data is strictly controlled through role-based access control (RBAC). Two different user roles are defined: one for reading data and another for both reading and writing data.
- The admin user has exclusive write access to the databases, ensuring that only authorized changes can be made.

## References

- Include links to any relevant documentation, API references, or resources that provide additional information about the data design, databases used, or security protocols implemented.
