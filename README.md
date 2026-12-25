
# Document Editor (Low-Level Design)

A simple, extensible document editor built to practise object-oriented design and SOLID principles.

## Features

- Add text, images, new lines and tab spaces to a document
- Render the document as a single output
- Save the document to file storage, with room for database storage
- Add new element types without changing existing ones

## Class Diagram

```mermaid
classDiagram
    class DocumentElement {
        <<interface>>
        +render() string
    }
    class Document {
        -elements
        +addElement(element)
        +render() string
    }
    class Persistence {
        <<interface>>
        +save(data)
    }
    class DocumentEditor {
        -document
        -storage
        +addText(text)
        +addImage(path)
        +addNewLine()
        +addTabSpace()
        +renderDocument() string
        +saveDocument()
    }

    DocumentElement <|.. TextElement
    DocumentElement <|.. ImageElement
    DocumentElement <|.. NewLineElement
    DocumentElement <|.. TabSpaceElement
    Persistence <|.. FileStorage
    Persistence <|.. DBStorage
    Document o-- DocumentElement
    DocumentEditor --> Document
    DocumentEditor --> Persistence
```

## Components

| Component | Responsibility |
|---|---|
| `DocumentElement` | Common interface for everything that can appear in a document |
| `TextElement`, `ImageElement`, `NewLineElement`, `TabSpaceElement` | Render one type of content each |
| `Document` | Holds the elements in order and renders them |
| `Persistence` | Abstraction for saving a document |
| `FileStorage`, `DBStorage` | Concrete storage implementations |
| `DocumentEditor` | Entry point that the client uses |

## Design Principles

- **Single Responsibility:** content, rendering of each element and storage live in separate classes.
- **Open/Closed:** a new element or storage type is added as a new class.
- **Liskov Substitution:** any element or storage implementation can replace its interface.
- **Dependency Inversion:** `DocumentEditor` depends on `Persistence`, not on a specific storage.

## Example Flow

1. Create a `Document` and a storage object.
2. Pass both to `DocumentEditor`.
3. Add text, images and line breaks.
4. Render the document.
5. Save it.

## Getting Started

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

Then compile and run the main file using your language's toolchain.

## Future Improvements

- Undo and redo (Command pattern)
- Text formatting such as bold and italics (Decorator pattern)
- Export to PDF or HTML (Strategy pattern)
- Real database storage
