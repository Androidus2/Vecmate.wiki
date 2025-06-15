1. Diagramă UML - Clase principale
Această diagramă de clasă reprezintă relațiile dintre componentele principale ale aplicației de desenare.
- `MainWindow` gestionează interfața și interacționează cu `DrawingManager`.
- `DrawingManager` coordonează toate acțiunile legate de desen, instrumente și comenzi.
- Comenzile (`AddCommand`, `RemoveCommand`, `MoveCommand`) urmează pattern-ul Command.
- Instrumentele de desen (`BrushTool`, `EraserTool`, etc.) sunt activate și controlate de manager.
- `BaseItem` este clasa de bază pentru obiectele desenabile precum `StrokeItem` și `RasterItem`.

![image](https://github.com/user-attachments/assets/935565ab-446f-48d5-8f82-8860ab333077)

2. Diagramă de Activitate - Procesul de Desen
Această diagramă ilustrează fluxul principal atunci când un utilizator selectează un instrument și interacționează cu scena de desen:
- Utilizatorul selectează un instrument (ex: pensulă, radieră).
- `DrawingManager` activează instrumentul.
- Dacă este un instrument de tip desen, captează evenimentele de mouse și trasează pe scenă.
- Este generată o comandă (`AddCommand`) și salvată în stiva de undo pentru refacere ulterioară.

![image](https://github.com/user-attachments/assets/8ad160e8-d5c1-4be3-9976-0b7a66c61430)
