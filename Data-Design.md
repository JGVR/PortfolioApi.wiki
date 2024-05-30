# Data Design

This section provides a detailed overview of the data design, including the database schema, entity relationships, and security measures implemented to protect the data.

## Overview

The Portfolio API utilizes two main types of databases to store and manage data efficiently: MongoDB Atlas, a NoSQL database for storing portfolio information, and Pinecone Vector Database, a specialized database for managing vector data to enhance chatbot functionalities.

## Entities

### Persons

- **Description**: Contains information about the individual, including personal details and professional achievements.
- **Fields**:
  - `id`: Unique identifier for the individual.
  - `first_Name`: The person’s first name.
  - `last_Name`: The person’s last name.
  - `date_of_birth`: The date the person was born.
  - `hobbies`: A list of hobbies the person engages in.
  - `short_bio`: A short biography of the person.
  - `bio`: A full biography of the person.
  - `country_of_birth`: The country where the person was born.
  - `country_of_residence`: The country where the person resides.
  - `email_address`: The person’s email address.
  - `linkedIn_url`: The URL to the person’s LinkedIn profile.
  - `gitHub)_url`: The URL to the person’s GitHub profile.
  - `project_ids`: A list of project ids
  - `achievement_ids`: A list of achievement ids
  - `experience_ids`: A list of experience ids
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
  - `certificates`: Certificates earned by the individual.
  - `degrees`: Academic degrees earned by the individual.
- **Relationships**:
  - Many-to-One with Profiles.

## Chatbot
- **Description**: A Chatbot that will act as your "Assistance" to answer questions only about you.
 ### Data Classes:
  ### Message(ABC)
   - **Fields**:
     - `text`: str
  ### Question(Message)
   - **Fields**:
     - `text`: inherited from Message class. This field will hold the user's question.
  ### Answer(Message)
   - **Fields**:
    - `text`: inherited from Message class. This field will hold the chatbot answer to the user's question.
    - `question`: A Question object. Represents the user's question.
    - `chat_history`: Langchain ChatMessageHistory object. This field will hold the history of the conversation.
    - `completed`: A bool object. This field represents if the answered is completed.
   - **Methods**:
    - `from_chunks(cls, chunks: List[str], question: Question, chat_history: ChatMessageHistory) -> Answer`: Creates an answer object from chunks of text.
    - `serialize(self) -> Dict[str, Any]`: Converts the Answer object to a Dictionary.
  ### RelevantDoc
   - **Fields**:
    - content: str. This field contain the content of the relevant docs that the chatbot will use as context to answer the user's question.
   - **Methods**:
    - `serialize(self) -> Dict[str, Any]`: Converts the RelevantDoc object to a Dictionary.
  ### DocRetriever
   - **Fields**:
    - `vector_store`: Langchain MongoDBAtlasVectorSearch object. This will be used to extract the appropriate relevant docs from Atlas.
    - `k`: int. This property will control the amount of relevant documents that will be extracted from Atlas.
   - **Methods**:
    - `call(self, question: Question) -> List[RelevantDoc]`: method used to call the service class which will extract the relevant docs from Atlas.
  ### FollowUpQuestionBuilder
   - **Fields**:
    - `llm`: Langchain ChatOpenAI Object. This will be used to call the appropriate OpenAI llm.
   - **Methods**:
    - `call(self, question: Question, chat_history_summary: str) -> Question`: method used to call the service class which will reconstruct the user's question taking into account the conversation's history.
  ### ChatHistorySummarizer
   - **Fields**:
    - `llm`: Langchain ChatOpenAI Object. This will be used to call the appropriate OpenAI llm.
   - **Methods**:
    - `call(self, chat_history: ChatMessageHistory) -> str`: method used to call the service class which will summarize the conversation.
  ### ChatBot
   - **Fields**:
    - `llm`: Langchain ChatOpenAI Object. This will be used to call the appropriate OpenAI llm.
   - **Methods**:
    - `call(self, question: Question, chat_history_summary: str, relevant_docs: List[RelevantDoc]) -> str`: method used to call the service class which stream the chatbot response.
## Diagrams and Additional Components
### Model Data Classes UML 
![Data Classes drawio](https://github.com/JGVR/PortfolioApi/assets/54122915/820a4090-58f3-464f-97b4-e2a203efb25e)


### Collection Classes UML 
![Collection Classes - UML drawio (1)](https://github.com/JGVR/PortfolioApi/assets/54122915/e88dd301-5ef0-445a-9871-108b0af4015e)

### ChatBot Classes UML 
![ChatBot (1)](https://github.com/JGVR/PortfolioApi/assets/54122915/a1276fd5-f9d7-4a3a-a309-c1033931494e)

## Data Security

- Access to read and write data is strictly controlled through role-based access control (RBAC). Two different user roles are defined: one for reading data and another for both reading and writing data.
- The admin user has exclusive write access to the databases, ensuring that only authorized changes can be made.

## References

- Include links to any relevant documentation, API references, or resources that provide additional information about the data design, databases used, or security protocols implemented.
