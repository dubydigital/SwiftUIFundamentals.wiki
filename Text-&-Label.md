# Text
- Purpose: Displays plain or styled text.
- Use Case: Ideal for when you need to show text without an associated icon or when you need complete control over text styling.
-  Features:
   - Fully customizable with modifiers like .font(), .foregroundColor(), and .lineLimit().
   - Can display both plain strings and dynamic data (e.g., Text("Hello, World!") or Text("\(count)")).
   - Does not inherently support icons or images alongside the text.

# Label
- Purpose: Combines text and an icon (image or symbol) in one view.
- Use Case: Ideal for when you want to display a text with a corresponding icon, such as in a settings menu or action list.
- Key Features:
	- Automatically lays out text and icon (either horizontally or vertically, depending on the context).
	- You can use system SF Symbols or custom images as icons.
	- Provides a convenient API to create accessible and visually consistent labels.
