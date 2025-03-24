# Diagrams
The following diagrams were created in order to design the backend. 

## Context Diagram
![CCA-UD in IBM-ART - MyStocks CTX](https://github.com/user-attachments/assets/2f26347a-e8aa-4cd3-90a6-25e0b7589c42)

## Components Diagram
![CCA-UD in IBM-ART - MyStocks COMPS](https://github.com/user-attachments/assets/271ff982-0fef-4002-a80b-795c42ec9b19)

When designing the components, modularity was key in order to create a decoupled and maintainable backend. That is why it is divided into four components: models, analyzer, presenter and fetcher. It is worth noting that these components are not definitive and their responsibilities may vary slightly over time. For example, the models could also extend and take on responsibilities of accessing the DBs through a repository pattern.

## Class Diagram
![CCA-UD in IBM-ART - MyStocks CLASS](https://github.com/user-attachments/assets/39c1df0b-d4e3-45cc-a8f6-1e3967c2a786)

The previous components are extended to show more specific implementations. Both the Fetcher and Analyzer components use the strategy pattern through the interfaces as it allows for easier development of new "strategies" (steps or behaviours) while complying with the "API" they expose to other components.

## Database Schema
![CCA-UD in IBM-ART - MyStocks DB](https://github.com/user-attachments/assets/e91f9035-e535-4129-b880-5c4c98ba5780)
This is the simplest schema that was thought of to work for the necessary endpoints. However, if new requirements arise, this schema might require changes.