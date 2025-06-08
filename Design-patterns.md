1. Singleton Pattern

The Singleton we needed, since we have a drawing manager and there should only be 1 drawing manager.

![image](https://github.com/user-attachments/assets/5d93b30c-73e9-4768-9d9c-9bf513e7c268)


## 2. Command Pattern
Our project uses the Command pattern for drawing operations, particularly for undo/redo and copy/paste/cut operations.

### Core Components

#### Command
A Command is an object that encapsulates a single, reversible action. It packages all the information needed to both perform and undo an operation.

In Our Project:
-  Each user action is captured in a concrete class (AddCommand, RemoveCommand, MoveCommand, EraseCommand) that inherits from Qt's QUndoCommand.
Key Responsibility:
-  Holds the data for the action (e.g., the item to add) and implements the redo() and undo() logic.

Example (AddCommand.cpp): 

![image](https://github.com/user-attachments/assets/dae9fd1f-9f46-4b9a-bc3b-9f081f39029a)

#### Receiver
The Receiver is the object that contains the business logic and performs the actual work. It's the "engine" that the Command object operates on.

In Our Project:
- The primary Receiver is the DrawingScene. It owns the collection of items and knows how to modify the canvas (addItem(), removeItem()).
- Key Responsibility: To execute the low-level operations requested by a Command. The Command doesn't know how to add an item to a scene, it just knows to tell the DrawingScene to do it.

Example: In AddCommand::redo(), myScene is the receiver with addItem(myItem)

#### Invoker
The Invoker is the manager that executes commands and tracks their history, without knowing the specific details of any command

In Our Project:
- The QUndoStack is our Invoker. It is managed by MainWindow and accessed via a convenience method in the DrawingManager singleton.
Key Responsibility: 
- To maintain the undo/redo history.
- When we call m_undoStack->push(command), the Invoker calls redo() on the command and adds it to its history. 
- It is completely decoupled from AddCommand, MoveCommand, etc.

Example (DrawingManager.cpp):

![image](https://github.com/user-attachments/assets/ed30c42e-4000-49ca-9af7-54e86d839414)


#### Client
The Client is the "smart" component that decides when to create a command and what information to put in it. It translates user input into a concrete command object.

In Our Project:
- This role is primarily filled by our Tool classes (BrushTool, FillTool, SelectTool) and methods within DrawingManager (e.g., for cut/paste).
Key Responsibility:
- To interpret a user's actions (like a mouse drag or a key press), assemble a Command object with the correct Receiver and data, and then pass it to the Invoker.

Example (FillTool.cpp - applyFill): 

![image](https://github.com/user-attachments/assets/c95a72fa-b033-4c41-899c-827ac8634dc8)
