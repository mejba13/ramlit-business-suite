---
name: excalidraw
description: Create and edit Excalidraw diagrams, flowcharts, wireframes, system architecture diagrams, UML diagrams, and visual sketches. Use when the user asks to create diagrams, draw flowcharts, visualize architecture, sketch UI mockups, or create any visual representations.
---

# Excalidraw Diagram Creator

## Purpose

This skill helps you create Excalidraw diagrams in JSON format that can be imported into Excalidraw (https://excalidraw.com). Excalidraw is a virtual whiteboard for sketching hand-drawn-like diagrams.

## When to Use This Skill

Use this skill when the user asks to:
- Create flowcharts, process diagrams, or workflows
- Design system architecture diagrams
- Draw UML diagrams (class, sequence, component, etc.)
- Sketch UI mockups or wireframes
- Visualize data flows or relationships
- Create any kind of diagram or visual representation

## Instructions

### 1. Understanding User Requirements

When a user requests a diagram:
1. Ask clarifying questions if the requirements are unclear
2. Identify the type of diagram needed (flowchart, architecture, UML, wireframe, etc.)
3. Understand the key components and relationships to visualize

### 2. Creating Excalidraw Diagrams

Generate Excalidraw diagrams as JSON files with the `.excalidraw` extension. The JSON structure should include:
- **elements**: Array of shapes, arrows, text, and other visual elements
- **appState**: View settings and configuration
- **files**: Any embedded images (optional)

#### Basic Element Types:
- **rectangle**: For boxes, containers, components
- **diamond**: For decision points in flowcharts
- **ellipse**: For start/end points, or circular elements
- **arrow**: For connections and relationships
- **text**: For labels and annotations
- **line**: For simple connections

#### Element Properties:
- `id`: Unique identifier for each element
- `type`: Element type (rectangle, diamond, ellipse, arrow, text, line)
- `x`, `y`: Position coordinates
- `width`, `height`: Dimensions
- `strokeColor`: Border color
- `backgroundColor`: Fill color
- `fillStyle`: Fill pattern (solid, hachure, cross-hatch)
- `strokeWidth`: Border thickness
- `roughness`: Hand-drawn effect intensity (0-2)
- `opacity`: Transparency (0-100)
- `groupIds`: For grouping elements together
- `boundElements`: Links to connected arrows
- `text`: Text content for text elements

### 3. Common Diagram Patterns

#### Flowchart:
- Use **diamonds** for decisions
- Use **rectangles** for processes
- Use **ellipses** for start/end
- Use **arrows** to show flow direction
- Add **text** elements for labels

#### System Architecture:
- Use **rectangles** for components/services
- Use **arrows** to show data flow or dependencies
- Group related components using `groupIds`
- Use different colors to distinguish layers (frontend, backend, database)

#### UML Class Diagram:
- Use **rectangles** divided into sections (class name, attributes, methods)
- Use **arrows** with different styles for relationships (inheritance, composition, association)

#### Wireframe:
- Use **rectangles** for UI containers and buttons
- Use **text** elements for labels and content placeholders
- Use nested rectangles for hierarchical layouts

### 4. Best Practices

1. **Layout**: Space elements evenly with adequate padding (typically 50-100px between elements)
2. **Colors**: Use a consistent color scheme:
   - Primary elements: `#1e88e5` (blue)
   - Secondary elements: `#43a047` (green)
   - Warning/decisions: `#fb8c00` (orange)
   - Error/critical: `#e53935` (red)
   - Background: `transparent` or light colors
3. **Arrows**: Always set `startBinding` and `endBinding` to connect to specific elements
4. **Text**: Keep text concise and readable
5. **Grouping**: Group related elements using `groupIds` for easier manipulation
6. **Hand-drawn style**: Use `roughness: 1` for a balanced hand-drawn look

### 5. Output Format

1. Create the Excalidraw JSON file with `.excalidraw` extension
2. Provide clear instructions on how to use it:
   - Visit https://excalidraw.com
   - Click "Open" or use Ctrl/Cmd + O
   - Select the generated `.excalidraw` file
   - The diagram will load in the editor
3. Explain the diagram structure and key elements
4. Offer to make modifications if needed

### 6. Iteration and Refinement

After creating a diagram:
- Ask if the user wants to modify any elements
- Offer to add more detail or simplify
- Suggest alternative layouts if applicable
- Be ready to regenerate with changes

## Examples

### Example 1: Simple Flowchart

User: "Create a flowchart for a login process"

Response: Create a flowchart with:
- Start (ellipse)
- Enter credentials (rectangle)
- Validate credentials (diamond)
- Success/failure paths (arrows)
- Login success / Show error (rectangles)
- End (ellipse)

### Example 2: System Architecture

User: "Draw a microservices architecture diagram"

Response: Create a diagram showing:
- Frontend layer (grouped rectangles)
- API Gateway (rectangle)
- Multiple microservices (rectangles with different colors)
- Database instances (cylinders or rectangles)
- Message queue (rectangle)
- Arrows showing communication flow

### Example 3: UML Class Diagram

User: "Create a class diagram for a blog system"

Response: Create a UML diagram with:
- Post class (rectangle with sections)
- User class (rectangle with sections)
- Comment class (rectangle with sections)
- Inheritance/association arrows connecting them

## Tips

- Start simple and add complexity based on user feedback
- Use consistent spacing and alignment for professional look
- Leverage colors meaningfully to distinguish different types of elements
- Always explain what each part of the diagram represents
- Provide the file in a format ready to import into Excalidraw

## Technical Reference

For detailed Excalidraw JSON schema and advanced features, see supporting documentation in `reference.md` if needed.
