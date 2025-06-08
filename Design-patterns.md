## 1. Singleton Pattern

The Singleton we needed, since we have a drawing manager and there should only be 1 drawing manager.

![image](https://github.com/user-attachments/assets/5d93b30c-73e9-4768-9d9c-9bf513e7c268)


## 2. Command Pattern
Our project uses the Command pattern for drawing operations, particularly for undo/redo and copy/paste/cut operations.

### Core Components

#### Command
An object encapsulating a reversible action with all data needed for execution and reversal.
- Concrete classes (AddCommand, RemoveCommand, etc.) inherit from QUndoCommand
- Stores action data and implements redo()/undo() logic

![image](https://github.com/user-attachments/assets/dae9fd1f-9f46-4b9a-bc3b-9f081f39029a)

#### Receiver
Contains business logic and performs the actual work when commands execute.
- DrawingScene manages the canvas (addItem(), removeItem())
- Executes low-level operations requested by commands

Example: In AddCommand::redo(), myScene is the receiver with addItem(myItem)

#### Invoker
Executes commands and tracks history without knowing command specifics.
- QUndoStack managed by MainWindow and accessed via DrawingManager
- Maintains undo/redo history and calls redo() when commands are pushed
- Decoupled from concrete command classes

![image](https://github.com/user-attachments/assets/ed30c42e-4000-49ca-9af7-54e86d839414)

#### Client
Creates and configures command objects based on user actions.
- Tool classes (BrushTool, FillTool, SelectTool) and DrawingManager methods
- Translates user input into commands with appropriate data and receivers

![image](https://github.com/user-attachments/assets/c95a72fa-b033-4c41-899c-827ac8634dc8)