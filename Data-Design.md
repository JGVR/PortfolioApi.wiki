# Data Design

This section provides a detailed overview of the data design, including the database schema, entity relationships, and security measures implemented to protect the data.

## Overview

The Portfolio Project utilizes two main types of databases to store and manage data efficiently: MongoDB Atlas, a NoSQL database for storing portfolio information, and Pinecone Vector Database, a specialized database for managing vector data to enhance chatbot functionalities.

## Entities

### Profiles

- **Description**: Contains information about the individual, including personal details and professional achievements.
- **Fields**:
  - `_id`: Unique identifier for the individual.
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
- **Relationships**:
  - One-to-Many with Projects, Experience, and Achievements.

### Projects

- **Description**: Represents projects the individual has worked on.
- **Fields**:
  - `_id`: Unique identifier for the project.
  - `profileId`: Identifier linking to the individual’s profile.
  - `Description`: Detailed description of the project.
  - `techStack`: Technologies used in the project.
  - `Images`: URLs to images related to the project.
  - `url`: Link to the project, if available.
- **Relationships**:
  - Many-to-One with Profiles.

### Experience

- **Description**: Work experience records of the individual.
- **Fields**:
  - `_id`: Unique identifier for the job experience.
  - `profileId`: Identifier linking to the individual’s profile.
  - `companyName`: The company's name.
  - `jobTitle`: The title of the job.
  - `jobDescription`: Description of the job role.
  - `startDate`: The start date of the position.
  - `endDate`: The end date of the position, if applicable.
  - `keyProjects`: Projects undertaken during the job.
- **Relationships**:
  - Many-to-One with Profiles.

### Achievements

- **Description**: Academic and professional achievements of the individual.
- **Fields**:
  - `_id`: Unique identifier for the achievement.
  - `profileId`: Identifier linking to the individual’s profile.
  - `Certificates`: Certificates earned by the individual.
  - `Degrees`: Academic degrees earned by the individual.
- **Relationships**:
  - Many-to-One with Profiles.

## Data Security

- Access to read and write data is strictly controlled through role-based access control (RBAC). Two different user roles are defined: one for reading data and another for both reading and writing data.
- The admin user has exclusive write access to the databases, ensuring that only authorized changes can be made.

## References

- Include links to any relevant documentation, API references, or resources that provide additional information about the data design, databases used, or security protocols implemented.
