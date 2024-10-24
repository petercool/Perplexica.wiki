To illustrate the updated class and sequence diagrams for the enhanced academic search functionality using Mermaid, we will reflect the changes and additions in the code. This includes focusing on the academic search retriever and answering chains, and the interactions between components.

### Class Diagram

The class diagram will include the main components and their interactions related to the academic search functionality.

```mermaid
classDiagram
    class BaseMessage {
        <<interface>>
    }

    class BaseChatModel {
        <<interface>>
    }

    class Embeddings {
        <<interface>>
    }

    class Document {
        +String pageContent
        +Object metadata
    }

    class RunnableSequence {
        +from(Array~Runnable~): RunnableSequence
    }

    class RunnableMap {
        +from(Object): RunnableMap
    }

    class RunnableLambda {
        +from(Function): RunnableLambda
    }

    class StringOutputParser {
        +parse(String): String
    }

    class EventEmitter {
        +emit(String, Object)
    }

    class ChatOpenAI {
        +temperature: Number
    }

    class basicAcademicSearchRetrieverChain {
        +createBasicAcademicSearchRetrieverChain(BaseChatModel): RunnableSequence
    }

    class basicAcademicSearchAnsweringChain {
        +createBasicAcademicSearchAnsweringChain(BaseChatModel, Embeddings, String): RunnableSequence
    }

    class handleAcademicSearch {
        +basicAcademicSearch(String, Array~BaseMessage~, BaseChatModel, Embeddings, String): EventEmitter
    }

    BaseChatModel <|-- ChatOpenAI
    RunnableSequence <|-- basicAcademicSearchRetrieverChain
    RunnableSequence <|-- basicAcademicSearchAnsweringChain
    EventEmitter <.. handleAcademicSearch
    Document --> RunnableLambda
    StringOutputParser --> RunnableLambda
    RunnableMap --> RunnableSequence
    RunnableLambda --> RunnableSequence
    RunnableSequence --> RunnableSequence
```

### Sequence Diagram

The sequence diagram will depict the process flow when an academic search is performed, capturing the interaction between components.

```mermaid
sequenceDiagram
    participant User
    participant handleAcademicSearch
    participant basicAcademicSearchAnsweringChain
    participant basicAcademicSearchRetrieverChain
    participant RunnableSequence
    participant RunnableLambda
    participant EventEmitter

    User->>handleAcademicSearch: call handleAcademicSearch(message, history, llm, embeddings, mode)
    handleAcademicSearch->>basicAcademicSearchAnsweringChain: createBasicAcademicSearchAnsweringChain(llm, embeddings, mode)
    basicAcademicSearchAnsweringChain->>basicAcademicSearchRetrieverChain: createBasicAcademicSearchRetrieverChain(llm)
    basicAcademicSearchRetrieverChain->>RunnableSequence: from([...])
    RunnableSequence->>RunnableLambda: pipe(...)
    RunnableLambda->>RunnableSequence: pipe(...)
    RunnableSequence->>RunnableSequence: withConfig(...)
    RunnableSequence->>EventEmitter: streamEvents(...)
    EventEmitter->>handleAcademicSearch: emit data
    handleAcademicSearch->>User: return EventEmitter
```

### Explanation

-  **Class Diagram**: This diagram shows the main components and their relationships. The interfaces `BaseMessage`, `BaseChatModel`, and `Embeddings` are used to denote expected types. The `RunnableSequence` and `RunnableLambda` are used to compose the processing chains, specifically for academic searches.

-  **Sequence Diagram**: This diagram outlines the flow of an academic search request, from invoking `handleAcademicSearch` to processing via `RunnableSequence` and `RunnableLambda`, and finally streaming events back via `EventEmitter`.
