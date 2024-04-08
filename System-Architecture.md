# System Architecture

This section outlines the high-level architecture and component design of the PortfolioApi, providing insight into how the system is structured to deliver its functionality efficiently and effectively.

## Component Design

### API

The API System is where the data is processed, stored, and managed. It includes:

- **Databases**:
  - **MongoDB Atlas**: Stores detailed information about the individual, including work experiences and project details.
  - **Pinecone Vector Database**: Utilizes vector storage to enhance the functionality of the chatbot, making data retrieval for queries more efficient.

- **Security**: Implementing restricted access to certain API endpoints to ensure that only authorized users can perform sensitive operations.

## References

- Include links to any external documentation, libraries, or frameworks used in the architecture and design of the system.
