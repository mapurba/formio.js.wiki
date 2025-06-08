
**Design Document: D3 + Angular Policy Editor Library**

**Version:** 1.0 (Based on provided documentation as of 2023-2025 development timeline)

**Authors/Contributors:** Development by teams under the copyright of **Open Text Corporation**. Specific individuals are not named in the source material.

**Date:** Current (Compiled based on provided sources)

----------
Sure! Here's your **Table of Contents** formatted cleanly with proper indentation and line breaks for clarity:

----------

**Table of Contents**

1.  Overview
    
2.  Goals
    
3.  Non-Goals
    
4.  Revision History / Development Context
    
5.  High-Level Architecture  
    5.1. Component Hierarchy  
    5.2. Data Flow and Rendering Process  
    5.3. D3 Integration Patterns  
    5.4. Angular Architecture  
    5.5. Service Layer
    
6.  Detailed Design: Key Components and Systems  
    6.1. Graph Core Components  
    6.1.1. `base-graph.ts`  
    6.1.2. `tree-chart.ts`  
    6.1.3. `zoom-handler.ts`  
    6.1.4. `nested-graph-layout.ts`  
    6.1.5. `render-nodes.ts`  
    6.1.6. `rule-graph.component.ts`  
    6.2. Node Components  
    6.2.1. `action-node/` (`action-node.component.ts`)  
    6.2.2. `condition-node/` (`condition-node.component.ts`)  
    6.2.3. `default-node/` (`default-node.component.ts`)  
    6.2.4. `info-node/` (`info-node.component.ts`)  
    6.2.5. `hidden-node/` (`hidden-node.component.ts`)  
    6.3. XML Data Handling  
    6.3.1. `XmlUtilityService`  
    6.3.2. `XsdParserService`  
    6.3.3. `XmlStateService`  
    6.3.4. `xml-editor/` (`xml-editor.component.ts`)  
    6.3.5. `graph-footer/` (`graph-footer.component.ts`)  
    6.3.6. Namespace Management (`namespace-definitions/namespace-definitions.component.ts`)  
    6.4. Interactive Editing & Data Integration  
    6.4.1. `edit-form.ts`  
    6.4.2. Argument/Value Builders (`arg-builder/arg-builder.component.ts`, `action-arg-builder/action-arg-     builder.component.ts`, `argument-value-list-builder/argument-value-list-builder.component.ts`, `named-string-builder/named-string-builder.component.ts`, `named-string-builder/string-builder-schema.ts`)  
    6.4.3. Data Browsers (Dialogs) (`application-schema-browser/`, `schema-class-browser/`, `schema-browser/`, `object-browser/`, `variable-selector/`)  
    6.4.4. `xpath-builder/` (`xpath-builder.component.ts`)  
    6.4.5. `vertical-menu/` (`vertical-menu.component.ts`)  
    6.4.6. Confirmation Dialogs (`confirmation-modal/`, `delete-confirmation.component.ts`)  
    6.5. Pseudo-Code View  
    6.5.1. `pseudo-code-view/` (`pseudo-code-view.component.ts`)  
    6.6. Top-Level Components  
    6.6.1. `policy-graph/` (`policy-graph.component.ts`)  
    6.6.2. `common-policy/` (`common-policy.component.ts`)  
    6.7. Common Utilities and Modules  
    6.7.1. `common/` and `common/src/`  
    6.7.2. `src/classes/flextree.ts`  
    6.7.3. `src/classes/index-browser.ts`  
    6.7.4. Event Utilities (`TileEvent`, `TileType`, `event-listener-util.ts`)
    
7.  Interactions and User Experience  
    7.1. Node Interactions  
    7.2. Expanding/Collapsing Nested Structures  
    7.3. Form-Based Editing and Data Selection  
    7.4. Contextual Menus and Dialogs  
    7.5. XML Editor and Graph Synchronization  
    7.6. Zoom and Navigation
    
8.  Extensibility and Customization
    
9.  Special Considerations  
    9.1. Performance  
    9.2. Browser Compatibility  
    9.3. Accessibility
    
10.  File/Component Map
    
11.  Future Roadmap
    
12.  Copyright Information
    

----------

If you want this in **Markdown** format (with proper numbering and indentation) or any other style, just say!
----------

**1. Overview**

The **D3 + Angular Policy Editor Library** is a software component designed to provide a rich, interactive graphical user interface for visualizing, understanding, and interactively editing complex policy documents. Policies are fundamentally structured in XML format. The library represents these policies as a **hierarchical graph structure**, making complex policies easier to understand and edit compared to manipulating raw XML directly. It achieves this by leveraging the strengths of two powerful JavaScript frameworks: **D3.js for rendering complex graph structures and handling low-level DOM manipulation (specifically SVG)**, and **Angular for building the modular component-based UI, managing data flow, and providing interactive editing capabilities**.

**2. Goals**

Based on the documentation, the key goals of this library are to:

-   Provide a **user interface for visualizing, understanding, and interactively editing complex policy rules**.
-   **Represent policies as a hierarchical graph structure**.
-   Make complex policies **easier to understand and edit compared to raw XML**.
-   Provide **reusable, configurable graph components** for Angular applications.
-   **Leverage D3.js** for powerful SVG-based rendering and interactivity.
-   Support **complex features like zoom, pan, recenter, and custom layouts**.
-   Maintain **Angular best practices** (change detection, encapsulation, etc.).
-   Allow **easy extension for new graph types and behaviors**.

**3. Non-Goals**
Certainly! Here’s your text formatted for clarity and readability:

----------

The provided sources do not explicitly list any non-goals for this project.

----------

### 4. Revision History / Development Context

Development of the D3 + Angular Policy Editor Library began around **2023**, as indicated by copyright dates on initial components like  
`action-node/action-node.component.md`.

-   Foundational elements like `base-graph.ts` were developed early to establish core graph structure and XML handling.
    
-   The core layout engine, utilizing `flextree.ts` and `nested-graph-layout.ts`, was implemented to provide dynamic hierarchical layout.
    
-   Basic node rendering logic (`render-nodes.ts`) and initial interactive node components (`action-node`, `condition-node`, `default-node`) were built.
    
-   Key infrastructure like zoom (`zoom-handler.ts`) and XML handling utilities (`XmlUtilityService`, `XsdParserService`, `XmlStateService`) followed.
    
-   Development then focused on interactive forms (`edit-form.ts`, `arg-builder/`, etc.) and data browsers (various `*-browser.component.ts` components) to support rich editing capabilities.
    
-   Core policy editor components like `rule-graph.component.ts` and `policy-graph/policy-graph.component.ts` were developed to orchestrate the UI.
    
-   Specialized views (`xml-editor/`, `pseudo-code-view/`) and common library elements (`common/`) were created.
    

-   **Angular:** The primary structural framework for the user interface. It manages components, data flow, and interactivity. Acts as the orchestrator for the UI elements.
-   **D3.js:** The primary library for data-driven document manipulation, specifically used here for rendering the SVG-based policy graph visualization, handling layout calculation, and managing low-level DOM interactions for the graph.
-   **Policy XML Document:** The central "character" representing the data being edited and visualized. It is the source of truth for the policy definition, manipulated by various components and services.
-   **Policy Graph (Visualization):** The visual representation of the Policy XML Document. It acts as the primary interactive interface for users to understand and edit the policy structure.
-   **Flextree Layout Algorithm:** An "actor" within the D3 ecosystem, specifically responsible for calculating the positions of nodes in the hierarchical graph layout, ensuring visual clarity and efficient use of space.
-   **XmlUtilityService:** A core "actor" providing essential services for interacting with the Policy XML Document, performing tasks like parsing, serialization, XPath querying, and generating pseudo-code. It acts as a central data access and manipulation layer for XML.
-   **XsdParserService:** An "actor" responsible for understanding the structure and rules defined in the XML Schema Definition (XSD). It validates the Policy XML Document and provides information about valid elements, attributes, and data types.
-   **XmlStateService:** An "actor" responsible for managing the current state of the Policy XML Document data across different parts of the application (e.g., syncing changes between the graph and the XML editor).
-   **RuleGraphComponent:** A major "actor" in the UI, responsible for rendering and managing the interactive rule graph. It translates XML data into the graph structure, handles user interactions on the graph, and orchestrates updates to the visualization and underlying data.
-   **PolicyGraphComponent:** The top-level "actor" in the UI, responsible for assembling and managing the entire policy editor interface, including the rule graph, XML editor, and other views. It handles overall policy management features.
-   **XMLEditorComponent:** An "actor" providing a text-based interface for interacting with the raw Policy XML Document, offering features like syntax highlighting, validation, and error reporting.
-   **RenderNodes (Process/Component):** The "actor" (implemented through a class or set of functions) responsible for the actual drawing of the policy graph nodes onto the SVG canvas based on their data and calculated layout.
-   **EditForm (Base Class/Concept):** The conceptual "actor" representing the system for displaying and managing interactive forms used to edit the properties of individual nodes within the policy.
-   **Browser Environment (Conceptual):** The "actor" that provides the context for running the application, including handling file input, memory management, and browser-specific features managed by components like index-browser.ts.





The project also has a stated future roadmap for further enhancements.

----------

If you want this formatted in Markdown, HTML, or any other style, just let me know!
**5. High-Level Architecture**

The library employs a **hybrid D3 + Angular approach**. **D3 is used for low-level rendering of graph elements onto an SVG canvas**, handling visualization, layout, and basic event listeners on the SVG. **Angular provides the component structure, data binding, and interaction logic**. Angular components are often embedded within the D3-rendered SVG using `<foreignObject>` elements, allowing the interactivity and structure of Angular to exist within the D3 visualization.

**5.1. Component Hierarchy**

The architecture is structured as a hierarchy of reusable Angular components:

-   **Base Classes:** `base-graph.ts` provides foundational logic (SVG, zoom state, XML parsing). `EditForm` handles dynamic forms and editing logic. `ZoomHandler` adds zoom/pan/recenter controls. `TreeChart` extends `ZoomHandler` to set up the SVG canvas. `RenderNodes` extends `EditForm` and handles the detailed D3 rendering of node types.
-   **Layout:** `NestedGraphLayout` implements custom layout algorithms like flextree.
-   **Core Graph Component:** `RuleGraphComponent` is the main orchestrator for the graph view, extending `RenderNodes` and managing data, layout selection, and user events.
-   **Specialized Node Components:** Angular components like `ActionNodeComponent`, `ConditionNodeComponent`, `DefaultNodeComponent`, `InfoNodeComponent`, and `HiddenNodeComponent` handle the specific UI and logic for different node types rendered within the graph.
-   **Top-Level Container:** `PolicyGraphComponent` serves as the main component integrating the graph, XML editor, and other views.
-   **Editing/Data Browsers:** Numerous components provide forms, builders, and dialogs for editing node properties and selecting external data (`arg-builder/`, `xpath-builder/`, `application-schema-browser/`, etc.).
-   **Utility Services:** Angular services provide shared logic for XML handling, translation, state management, and data fetching.

**5.2. Data Flow and Rendering Process**

1.  **XML Data Input:** XML policy data is provided to the top-level component (`PolicyGraphComponent`) and passed down to the graph component (`RuleGraphComponent`). The `policy-graph.component.ts` shows that incoming policy data is base64 decoded and set to the `XmlStateService`.
2.  **Parsing and Transformation:** `RuleGraphComponent` receives the XML string, parses it using methods from `base-graph.ts` (via `XmlUtilityService`), and transforms it into a hierarchical JavaScript object suitable for D3.
3.  **Layout Calculation:** The hierarchical data is passed to a layout algorithm instance (e.g., `NestedGraphLayout` configured with `flextree`). The layout calculates the x and y coordinates for each node.
4.  **Rendering:** `RenderNodes` (extended by `RuleGraphComponent`) uses D3 to bind the layout data to SVG elements. It appends graphical elements (paths for links, foreignObjects for nodes) to the SVG canvas.
5.  **Angular Component Embedding:** Within the foreignObjects, specialized Angular node components (`action-node`, `condition-node`, `default-node`, etc.) are embedded to provide the node's visual representation and handle user interactions.
6.  **User Interaction:** User actions on the nodes (clicks, toggles) trigger events emitted by the embedded Angular components. These events are handled by `RenderNodes` and `RuleGraphComponent`, leading to updates in the data or UI state.
7.  **Data Updates and Re-rendering:** Changes resulting from user edits or actions (like collapsing/expanding) update the underlying XML data (often managed via `XmlStateService`). This triggers a re-rendering cycle (`rerenderGraph` in `RuleGraphComponent`), updating the graph visualization to reflect the new data.

**5.3. D3 Integration Patterns**

**D3 is used extensively for SVG manipulation, layout calculations, and low-level event handling on SVG elements**.

-   **SVG Creation and Updates:** D3 is used to create the SVG container and append/update groups (`zoomGroup`), paths (links), and foreignObjects (nodes).
-   **Layout:** D3's hierarchical data structure (`d3.hierarchy`) is used, and a D3-compatible layout function (`flextree`) computes positions.
-   **Zoom and Pan:** D3's `d3.zoom()` behavior is configured and applied to the SVG's root group (`zoomGroup`) to enable interactive navigation. Custom handling prevents browser zoom.
-   **Event Handling:** D3 event listeners are attached to SVG elements for interaction like clicking nodes, though higher-level interaction logic is often handled by the embedded Angular components.
-   **Angular Integration:** **D3 logic is always wrapped within Angular methods and lifecycle hooks** (`ngOnInit`, `ngOnChanges`, `ngAfterViewInit`, component methods like `update`) to ensure D3 updates are coordinated with Angular's change detection and component lifecycle. `ViewChild` and `ElementRef` are used to get references to the SVG container element for D3 manipulation.

**5.4. Angular Architecture**

The library is built following a **modular Angular component architecture**.

-   **Components:** The UI is broken down into a hierarchy of reusable components. Each component is responsible for a specific part of the UI and its behavior, defined using standard Angular decorators (`@Component`, `@Input`, `@Output`).
-   **Modularity:** Components, directives, and services are grouped into Angular modules like `LibCommonModule` for shared elements and the main `PolicyEditorModule` for the entire library.
-   **Data Binding:** Angular's data binding (`@Input` for passing data down, `@Output` for emitting events up) is used for communication between components.
-   **Change Detection:** Angular's change detection system updates the DOM (or triggers D3 updates) when data changes. `ChangeDetectionStrategy.OnPush` is used in some components (`action-node`, `condition-node`, `info-node`, `default-node`, `pseudo-code-view`) for performance optimization. Manual change detection (`ChangeDetectorRef`) may be used when D3 manipulation occurs outside standard Angular data flows.
-   **Embedding Components in SVG:** A key pattern is the use of SVG `<foreignObject>` elements to embed standard Angular components within the D3-managed SVG canvas. This allows leveraging Angular's rich UI capabilities and event handling for the visual representation of graph nodes.

**5.5. Service Layer**

Angular services provide shared logic, data, and state management throughout the library.

-   **XML Handling Services:** `XmlUtilityService`, `XsdParserService`, and `XmlStateService` are crucial for parsing, validating, manipulating, and managing the state of the policy XML data.
-   **Data Services:** Services like `PolicyRestService`, `ObjectDataService`, `VariableDataService`, `ApplicationSchemaDataService`, and `MappingTableDataService` are injected into components (especially browsers and builders) to fetch external data required for policy editing.
-   **Utility Services:** Services like `TranslateService` (for localization), `TranslateConstantsService`, and others (`CommonService`, `XMLEditorService`) provide shared functions and constants.
-   **Dependency Injection:** Angular's DI system is used to provide instances of these services to components where they are needed.







**6. Detailed Design: Key Components and Systems**

This section details the purpose, responsibilities, core methods/features, and usage of the primary components and systems based on the provided documentation index and component descriptions.

**6.1. Graph Core Components**

These components form the foundation for the visual graph representation.

**6.1.1. `base-graph.ts`**

-   **Purpose:** Provides a **foundational class for all graph-based components**.
-   **Key Responsibilities:** Handles **core data, SVG management, and XML parsing/serialization logic**. Holds references to the SVG container, root node, layout, and zoom state. Abstracts common graph data and rendering state.
-   **Core Methods:** `parseXml(xml: string)`: Converts XML string to a DOM document. `convertXMLDocumentToString(xmlDoc: Node)`: Serializes a DOM node to string. `generate(xml: string)`: Parses XML to a JS object (using `fast-xml-parser`).
-   **Usage:** Extended by all other graph and visualization classes.

**6.1.2. `tree-chart.ts`**

-   **Purpose:** A specialized component **extending `ZoomHandler` to set up the SVG canvas and root group for D3 rendering**.
-   **Key Responsibilities:** Initializes the **SVG element and root group (`zoomGroup`)** for D3. Sets up background, cursor, and container properties.
-   **Core Methods:** `initializeCanvas()`: Prepares the SVG and group elements for rendering.
-   **Usage:** Used as a base for graph components that require a custom SVG canvas.

**6.1.3. `zoom-handler.ts`**

-   **Purpose:** Adds **zoom, pan, and recenter controls** to SVG-based graphs.
-   **Key Responsibilities:** Ensures **only the SVG is zoomed (not the entire page)**. Renders zoom control buttons inside the SVG using a `foreignObject`. Manages **D3 zoom behavior**, including custom filtering for wheel and modifier keys. Handles programmatic zoom and recenter actions.
-   **Core Methods:** `addControls()`: Injects zoom controls and attaches D3 event listeners. `setupZoomHandlers()`: Configures D3 zoom, custom wheel/scroll handling, and event filtering. `zoomHandler(scaleFactor)`: Programmatically zooms the SVG. `resetZoom()`: Recenters and resets zoom state. `getViewport()`, `rerender()`: Utility methods for responsive SVG sizing.
-   **Usage:** Extended by graph components (e.g., `TreeChart`) to provide interactive zooming and navigation.

**6.1.4. `nested-graph-layout.ts`**

-   **Purpose:** Implements the **layout logic for hierarchical (tree-like) graphs** using D3 and custom algorithms.
-   **Key Responsibilities:** Adjusts **node positions for visual clarity and spacing**. Initializes and configures the **flextree layout**. Provides methods to invert axes or update the tree structure as needed. Configures the flextree instance based on **dynamic node sizes** (`getNodeSize`).
-   **Core Methods:** `adjustNodePositions(root)`: Sets x/y coordinates for each node. `initializeFlextree()`: Returns a configured flextree layout instance. `updateTreeStructure(root)`: Updates the tree after changes (not fully shown). `getNodeSize(node)`: Determines the size of a node for layout calculation, with specific logic for conditions (`IF_CONDITIONS`) and actions (`ARG_ACTIONS`, `ACTIONS`).
-   **Usage:** Used by `RuleGraphComponent` to calculate and update node positions.


Here’s your content formatted neatly for clarity and easy reading:

----------

### 6.1.5. `render-nodes.ts`

-   **Purpose:**  
    Handles the **rendering of all node types** in the graph, including conditions, actions, info, hidden, and default nodes.
    
-   **Key Responsibilities:**  
    Provides methods for **rendering each node type using D3 and embedding Angular components**.  
    Manages **node highlighting, focus, and event callbacks**.  
    Uses **IntersectionObserver** to optimize rendering and cleanup of off-screen nodes.  
    Handles node-specific event listeners for editing, collapsing, and selection.  
    **Extends `EditForm`**.
    
-   **Core Methods:**
    
    -   `renderNodes()`: Dispatches rendering based on node type.
        
    -   `renderConditionOrActionNode()`, `renderConditionNode()`, `renderActionNode()`, `renderDefaultNode()`: Render logic for each node type, including appending `foreignObject` and embedding Angular components (`lib-condition-node`, `app-default-node-internal`, `lib-action-node`).
        
    -   `calculateDescendantBoundingBox(node)`: Computes bounding boxes for layout.
        
    -   `focusNode(xpath, event)`, `addOrEditNode(xpath, event, htmlId)`: Node focus and editing logic.
        
    -   `scrollToCenter(targetElement, container)`: Scrolls the SVG container to center a node.
        
    -   `calculateLinkPath(d, diagonal)`: Utility for custom link paths, used for rendering links between nodes.
        
    -   `renderLinks()`, `renderLinksEnter()`, `updateLinks()`, `removeLinks()`: D3 functions for handling link data binding and transitions.
        
    -   `renderHiddenNode()`, `renderInfoNode()`: Specific rendering logic for `hidden-node` and `info-node` components, including embedding them within foreignObjects.
        
    -   `highlightNodes(xpath)`, `highlightShowPathNodes()`, `highlightNodeOnSelection(xpath, highlightClass, timeout)`, `setActiveNode(highlightClass, timeout)`, `updateActiveState()`: Methods for managing node highlighting and active states based on XPath.
        
-   **Usage:**  
    Extended by `RuleGraphComponent` to provide all node rendering and event logic.
    

----------

If you want it in Markdown or another format, just ask!
**6.1.6. `rule-graph.component.ts`**

-   **Purpose:** The **central Angular component for rendering and managing interactive policy rule graphs**.
-   **Key Responsibilities:** **Receives XML policy data, parses it, and transforms it into a hierarchical structure for D3**. Manages **graph state**, including zoom, pan, and node selection. Handles **user actions** such as expanding/collapsing nodes, editing, and saving. Integrates with Angular services for XML utilities, translation, dialogs, and state management. Emits events for loading, editing, and other UI updates. **Extends `RenderNodes`**. Orchestrates graph rendering, interactions, and layout updates. Handles actions like collapsing/expanding nodes and groups.
-   **Core Methods:** `renderTreeChart()`: Initializes the D3 tree layout and triggers rendering. `update(t)`: Handles D3 data binding, node/link rendering, and transitions. `collapseCondition(d, value, needtorerender)`, `collapseActionGroup(d, value, needtorerender)`, `collapseActionContainer(d, value, needtorerender)`: Manage **expand/collapse logic** for different node types (conditional nodes, action groups, individual action containers). `rerenderGraph(onSave, xpath)`: Refreshes the graph when data changes by regenerating the hierarchy, highlighting, and updating D3. `saveForm(data)`: Updates the XML and graph after form edits. `expandCollapseWholeCondition(d, value, needtorerender)`: Handles collapsing/expanding all condition groups within a node. `expandCollapseConditionGroup(d, event1, needtorerender)`: Handles collapsing/expanding a single condition group. `createRule` (Input/Subscription): Listens for events to initiate the process of adding a new rule. `expandCollapse` (Input/Subscription): Listens for events to expand or collapse all nodes in the graph.
-   **Usage:** The **main entry point for the rule graph UI**, used in Angular templates and integrated with the rest of the application. It is contained within `PolicyGraphComponent`.

**6.2. Node Components**

These Angular components define the appearance and interaction logic for different types of nodes displayed in the D3 graph. They are typically embedded within SVG `<foreignObject>` elements by `render-nodes.ts`.

**6.2.1. `action-node/` (`action-node.component.ts`)**

-   **Purpose:** Angular component for rendering and managing an **“action node” or group** in the policy editor’s graph.
-   **Key Responsibilities:** Displays action node details, including **action count and controls**. Handles user interactions: **add action, collapse/expand, and menu options**. Receives XML and XPath as inputs, parses XML for internal use. **Emits events** for editing, adding, and selecting actions.
-   **Core Features:** Uses Angular’s `ChangeDetectionStrategy.OnPush` for performance. Integrates with utility services for XML and policy constants. Maintains internal state for toggling and tracking actions. Defines UI in `action-node.component.html` and styles in `action-node.component.scss`.
-   **Core Methods:** `toggleActionNode()`: Toggles the collapsed/expanded state and emits a `collapse` event. `emitAddAction()`: Emits an `edit` event with type `TileEvent.ADD_ACTION`. `showMoveOption()`: Determines if move options are available. `emitNodeSelection()`: Emits a `NODE_SELECTION` event.
-   **Usage:** Used by the graph rendering logic (`render-nodes.ts`) to display and manage action nodes within the policy graph.

**6.2.2. `condition-node/` (`condition-node.component.ts`)**

-   **Purpose:** Angular component for rendering and managing a **“condition node” or group** in the policy editor’s graph.
-   **Key Responsibilities:** Displays condition group details, including **count, AND/OR logic, and controls**. Handles user interactions: **add group, expand/collapse, AND/OR toggle, and menu options**. Receives condition data as input, parses and manages it internally. **Emits events** for editing, toggling, and selecting conditions. Integrates with Angular Material dialogs for confirmation (e.g., deletion) and translation services.
-   **Core Features:** Uses Angular’s `ChangeDetectionStrategy.OnPush` for performance. Maintains internal state for expansion, overflow, and menu items. Uses `ViewChild` for direct DOM access. Handles click and change events. Defines UI in `condition-node.component.html` and styles in `condition-node.component.scss`. Supports delete confirmation dialog integration.
-   **Core Methods:** `parseConditions(value)`: Parses the input condition data string. `calculateConditionsCount()`: Calculates the number of conditions for display. `initializeMenuItemsForMainCondition()`, `initializeMenuItemsForChild(child)`: Sets up context menu options dynamically. `onCollapse(value)`: Emits collapse events. `handleMenuAction(event, path, value)`: Handles various menu actions, including delete via a confirmation dialog. `handleToggleChange(event, node, value)`: Handles toggling node status (disabled, notrace). `addConditionGroup()`, `addCondition(child)`: Handles adding new condition groups or conditions. `moveUpDown(xpath, child)`: Checks if move options are available. `getDescription(condition)`: Generates pseudo-code description. `showUpandDown()`: Checks if parent move options are available.
-   **Usage:** Used by the graph rendering logic (`render-nodes.ts`) to display and manage condition nodes/groups.

**6.2.3. `default-node/` (`default-node.component.ts`)**

-   **Purpose:** Angular component for rendering and managing a **“default node”** in the policy editor’s graph. Used for **generic nodes** (rules, conditions, actions) that do not fit specialized types.
-   **Key Responsibilities:** Displays node details, including **title, type, status, and controls**. Handles user interactions: **edit, show menu, and node selection**. Manages **tooltips** and **menu items** for node actions (edit XML, enable/disable, etc.). Integrates with translation and dialog services (for delete confirmation).
-   **Core Features:** Uses Angular’s `ChangeDetectionStrategy.OnPush` for performance. Maintains internal state for tooltips, menu items, and node status. Handles click and menu actions. Defines UI in `default-node.component.html` and styles in `default-node.component.scss`. Supports delete confirmation dialog integration. Manages tooltip visibility and hover delays.
-   **Core Methods:** `initializeMenuItems()`: Sets up the context menu items, dynamically showing/hiding based on node data (e.g., move options, rule type). `parseInputData(data)`: Extracts title, path, type, and status (enabled/trace) from input data. `handleMenuAction(event, value)`: Handles menu actions like EDIT_XML, INSERT_BEFORE, MOVE_UP/DOWN, SHOW_PATH, DELETE (with confirmation dialog), emitting an `edit` event. `handleRuleCollapse(event, value)`: Emits collapse event for rule nodes. `handleToggleTraceChange(newValue)`, `handleToggleStatusChange(newValue)`: Update node status state and emit events. `showCollapseIcon()`: Determines if the collapse icon should be displayed. `onMouseEnter()`, `onMouseLeave()`, `showTooltip()`: Manage tooltip display on hover.
-   **Usage:** Used by the graph rendering logic (`render-nodes.ts`) to display and manage generic nodes.

**6.2.4. `info-node/` (`info-node.component.ts`)**

-   **Purpose:** Angular component for rendering and managing an **“info node”** in the policy editor’s graph. Typically used for **collapsed or summary states** of action nodes or sections.
-   **Key Responsibilities:** Displays **action count and node label** (implicitly, based on action count). Handles user interactions: **add action, expand node, show menu options**. Receives XPath, action count, and HTML ID as inputs. **Emits events** for editing, expanding, and node selection.
-   **Core Features:** Uses Angular’s `ChangeDetectionStrategy.OnPush` for performance. Integrates with utility services for XML and policy constants. Maintains internal state for action count, XPath, and HTML ID. Handles click and menu actions. Defines UI in `info-node.component.html` and styles in `info-node.component.scss` (currently empty).
-   **Core Methods:** `onButtonClick()`: Emits the `expand` event. `emitAddAction()`: Emits an `edit` event with `TileEvent.ADD_ACTION`. `handleMenuAction(event, path, value)`: Emits the `edit` event for menu actions (e.g., Edit XML, Show Path).
-   **Usage:** Used by the graph rendering logic (`render-nodes.ts`) to display and manage info nodes, especially when sections are collapsed.

**6.2.5. `hidden-node/` (`hidden-node.component.ts`)**

-   **Purpose:** Represents a **hidden node** in the policy editor’s graph. Used for nodes that should exist in the **data structure but not be rendered or interacted with directly in the UI**.
-   **Key Responsibilities:** Provides a **placeholder Angular component** for hidden nodes. Used by the graph rendering logic to **maintain structural integrity without displaying a visible node**.
-   **Core Features:** **Minimal implementation**: no logic or state, just a template and selector.
-   **Usage:** Instantiated by the graph rendering system (`render-nodes.ts`) when a node should be present in the data but hidden from the user interface. Often used in conjunction with `info-node` when collapsing elements.

**6.3. XML Data Handling**

The library has robust mechanisms for managing the underlying policy XML.

**6.3.1. `XmlUtilityService`**

-   **Purpose:** A **core service providing essential utilities for working with XML data**.
-   **Key Responsibilities:** Includes parsing XML strings to DOM objects, **querying XML using XPath**, converting XML to JSON or other data structures, handling namespace prefixes, validating XML syntax, and generating pseudo-code representations. Used across components that interact with policy data.
-   **Core Methods:** `stringToDom(value)`: Converts XML string to DOM. `nodeToJson(xmlDom)`: Converts DOM node to JSON. `findNodeByXPath(xpath, root)`: Finds a node in a data structure by its XPath. `setActive(xpath, highlightClass, updateAncestors)`: Manages active state/highlighting based on XPath. `validateXmlSyntax(policyString)`: Validates XML syntax. `getParentXPath(xpath)`: Gets the XPath of the parent node. `showMoveOptionForConditionAndActionContaniner(xpath, xmlDoc)`: Checks move options. `getMoveOptions(xpath, child)`: Gets specific move options. `getSudoCode(node, xmlDom)`: Generates pseudo-code. `focusOnNode(nodeXPath)`: Logic for finding the node ID to focus in the XML editor.
-   **Usage:** Heavily used by almost all components interacting with policy data.

**6.3.2. `XsdParserService`**

-   **Purpose:** A service responsible for **parsing the XML Schema Definition (XSD) and validating policy XML against it**.
-   **Key Responsibilities:** Helps identify structural and syntax errors based on the defined schema. Provides methods to retrieve schema details. Validates XML against the schema.
-   **Core Methods:** `validateXml(policyString)`: Performs XSD validation. `getElementByAttributeName(element, name, value)`: Finds schema elements. `extractElementDetails(elementNode)`: Extracts details about a schema element. `getVerbsAndNouns()`: Retrieves lists of valid policy verbs and nouns from the schema. `getSimpleTypeDetails(elementId)`: Gets simple type details. `getClassInformation(schemaURN)`: Fetches detailed information for a schema class. `getResourceTypes()`: Retrieves available resource types from the schema. `getClasses(resourceType)`: Fetches schema classes for a resource type.
-   **Usage:** Used by `XMLEditorComponent` for live validation, and by components like `EditForm` or `ArgBuilderComponent` to understand expected XML structure and types for forms.

**6.3.3. `XmlStateService`**

-   **Purpose:** Manages the **shared state of the policy XML data** across the application.
-   **Key Responsibilities:** Components can subscribe to changes in the XML state to update their views or logic. Provides undo/redo functionality. Holds a reference to the Monaco editor instance.
-   **Core Methods:** `setXml(xml, type)`: Sets the current XML state, potentially triggering history recording. `undo()`: Reverts to the previous XML state. `redo()`: Advances to the next XML state. `xml$`: Observable stream for subscribing to XML changes. `editorInstance`: Holds the Monaco editor instance reference.
-   **Usage:** Used by `PolicyGraphComponent` and `XMLEditorComponent` to synchronize the XML data, and by `PseudoCodeViewComponent`.

**6.3.4. `xml-editor/` (`xml-editor.component.ts`)**

-   **Purpose:** Provides a **dedicated interface for viewing and editing the raw policy XML**.
-   **Key Responsibilities:** Integrates the **Monaco editor** for syntax highlighting, basic error reporting, and advanced editing features. Interacts with `XsdParserService` for **schema validation**. Displays **validation errors** directly in the editor using Monaco decorations. Computes and displays **XPath for the current cursor position**. Supports programmatic highlighting of lines and substrings (e.g., for trace/debug). Emits events for XML status (valid/invalid) to disable save buttons. Integrates with `XmlStateService`.
-   **Core Methods:** `onMonacoInit(editor)`: Initializes the Monaco editor instance, sets up listeners, and configures features. `validateXMLAgainstXSD(policyString)`: Calls `XsdParserService` and updates editor markers. `computeXPathsMap(xmlString, endLineNumber)`: Maps line numbers to XPath. `performHighlight(lineNumber, endLineNumber)`: Highlights and scrolls to a specific line/range. `clearAllDecorations()`: Removes error markers. `policyXMLStatus` (Output): Emits validation results.
-   **Usage:** Used within `PolicyGraphComponent` as one of the main views for policy editing.

**6.3.5. `graph-footer/` (`graph-footer.component.ts`)**

-   **Purpose:** Provides a **footer component for the policy graph UI**. Displays **XML validation errors**, navigation controls, and error-focused actions.
-   **Key Responsibilities:** Subscribes to XML validation errors (via `XMLEditorService`) and displays them in a list. Allows users to **select an error and highlight the corresponding line in the XML editor**. Provides utility methods to extract element names and node types from error messages. Supports **focusing on specific nodes in the XML structure based on XPath**.
-   **Core Methods:** `ngOnInit()`: Subscribes to error updates. `selectError(error)`: Selects an error. `callhighlight(lineNumber)`: Calls `XMLEditorService` to highlight a line. `focusOnNode(nodeXPath)`: Calls `XMLEditorService` to focus on a node, handling XPath transformations for specific node types (`IF`, `AND`, `OR`). `getElementName(errorMessage)`: Extracts element name from error message.
-   **Usage:** Used as a persistent footer in the policy editor UI, providing error feedback and navigation for XML editing and validation workflows.

**6.3.6. Namespace Management (`namespace-definitions/namespace-definitions.component.ts`)**

-   **Purpose:** Dialog component for **viewing and editing XML namespace definitions** in a policy document.
-   **Key Responsibilities:** Allows users to manage **XML namespace prefixes and URLs**, including Java extension handling. Parses the policy XML to extract and display current definitions. Renders a form for editing, adding, or removing definitions. Supports validation for prefix and URL formats. Updates the policy XML document with new or modified definitions.
-   **Core Features:** Uses Angular reactive forms. Provides predefined options for common system/Java extension namespaces. Handles XML parsing and serialization for updates. Integrates with translation and XML utility services.
-   **Usage:** Used as a modal dialog in the policy editor for advanced XML namespace management. Opened via an event emitted from `EditForm`.

**6.4. Interactive Editing & Data Integration**

This system provides the user interface elements and logic for modifying policy nodes, building complex arguments, and selecting external data.

**6.4.1. `edit-form.ts`**

-   **Purpose:** Handles the **editing UI and logic for graph nodes**, including forms, dialogs, and validation.
-   **Key Responsibilities:** Provides **Angular forms for editing node properties**. Integrates with dialogs and other UI components for editing (e.g., data browsers, confirmation modals). Updates the graph and XML data after edits. Acts as a base class providing common properties and methods for forms and panels.
-   **Core Features:** Extends `TreeChart` (which extends `ZoomHandler` which extends `BaseGraph`). Manages form validity state (`isFormValid`). Handles opening/closing the side panel for editing (`_open`). Provides methods for opening common dialogs (`openModel`) like Variable Selector, Object Browser, Schema Browser, XPath Builder, etc.. Manages "inner panels" for nested editing interfaces.
-   **Core Methods:** `getHeading()`: Determines the form heading (Edit/Add Rule/Condition/Action). `updateFormValue($event, inputField, form)`, `isTokenTextFormField(inputField, form)`, `getFormValue(inputField, form)`: Utilities for handling XML fields embedded as token text within form inputs. `emitInnerPanelUpdate(event)`: Emits changes to nested panels. `checkFormData()`: Checks if the form has fields. `setFormValidState(formState)`: Sets form validity. `getAllFormControls(data)`: Stores the main form group. `closeInnerPanel()`, `closeAllPanels()`: Manage the visibility of nested panels. `saveForm(data)`: Placeholder method for saving form data (implemented in child classes like `RuleGraphComponent`). `highlightNodeOnSelection(xpath)`: Placeholder for highlighting (implemented in `RenderNodes`). `openNameSpaceDefinitionDialog()` (Output): Emits event to open namespace dialog.
-   **Usage:** Extended by `RenderNodes` and used by `RuleGraphComponent` for node editing. Also extended by `PseudoCodeViewComponent`.

**6.4.2. Argument/Value Builders** These components provide structured forms for building and editing complex arguments within policy nodes.

-   **`arg-builder/arg-builder.component.ts`**:
    
    -   **Purpose:** Provides a **highly dynamic and extensible argument builder component** for constructing and editing XML-based arguments.
    -   **Key Responsibilities:** Renders **dynamic forms** for argument editing, supporting nested and complex structures. Integrates with auxiliary components (object browser, schema browser, variable selector, mapping table browser, etc.) for advanced selection. Handles XML parsing, serialization, and validation for argument data. Supports dynamic field types, dropdowns, multi-value fields, and custom widgets. Emits events for closing the builder and updating inner panels. Provides utilities for argument filtering, search, and context-sensitive menus. Allows inserting/deleting nodes within the argument XML tree.
    -   **Core Features:** Uses Angular Material dialogs for auxiliary selection. Supports advanced XML manipulation and validation. Integrates with translation and utility services. Displays the argument structure as a tree (`argTree`, uses Angular CDK tree components). Implements drag-and-drop reordering of nodes (`drop`, `moveNode`).
    -   **Usage:** Used throughout the policy editor wherever complex argument structures need to be created or edited.
-   **`action-arg-builder/action-arg-builder.component.ts`** and **`argument-value-list-builder/argument-value-list-builder.component.ts`**: These components provide UI for building and editing **lists of argument values** or **action arguments**. They render form-driven interfaces for managing arguments, use services (`ListBuilderService` implicitly) to handle row population, emit update events, and integrate with translation services. They are used as sub-components in policy editing workflows.
    
-   **`named-string-builder/named-string-builder.component.ts`**: Provides a UI for building and editing **named string arguments for policy actions**. It renders a form, dynamically configures fields based on the action name, uses a list builder service, emits updates, and integrates with translation. Used wherever named string arguments need editing. The associated **`named-string-builder/string-builder-schema.ts`** defines the schema mapping action types to required/optional named string arguments.
    

**6.4.3. Data Browsers (Dialogs)** These components provide modal dialogs allowing users to browse and select external data (schemas, objects, variables, etc.) to insert into policy arguments via forms.

-   **`application-schema-browser/application-schema-browser.component.ts`**: Dialog-based browser for **application schema classes and attributes**. Presents a searchable, paginated table. Loads data via services, supports async loading and transformation. Handles selection, assignment, pagination, sorting, search. Emits selected values back to the parent form. Uses Angular Material dialogs and dynamic forms. Has associated HTML, CSS, and spec file. Used for schema-driven selection in forms.
-   **`schema-class-browser/schema-class-browser.component.ts`**: Dialog-based browser for **schema classes (resource types)**. Presents a searchable, selectable table. Loads data from schema service, transforms for table display. Handles selection, assignment, search filtering. Emits selected values back to the parent form. Uses Angular Material dialogs and dynamic forms. Has associated HTML and spec file. Used for schema-driven class selection. CSS is empty and inherits from shared styles.
-   **`schema-browser/schema-browser.component.ts`**: Dialog component for browsing and selecting **schema classes and attributes** from the policy schema. Supports both ILM and non-ILM applications. Loads and displays resource types, classes, and attributes. Renders tables for class/attribute selection with sorting, search. Integrates with Angular Material dialogs. Emits selected class or attribute back to the parent form. Dynamically generates forms to display selected schema/attribute details.
-   **`object-browser/object-browser.component.md`**: Dialog component for browsing and selecting **objects** (e.g., users, roles, entitlements). Provides a searchable, paginated table. Loads data via services, supports pagination and sorting. Handles selection and assignment. Emits selected value back to the parent form, formatting it potentially as token text. Can adapt based on whether selecting entitlements or other objects.
-   **`variable-selector/variable-selector.component.ts`**: Dialog component for selecting **variables** (LCV, GCV, driver, error, success). Provides a searchable, paginated table and menu for variable selection. Supports assignment to form fields. Loads variable lists from configuration sources.

**6.4.4. `xpath-builder/` (`xpath-builder.component.ts`)**

-   **Purpose:** Provides a comprehensive UI and logic for **building, editing, and evaluating XPath expressions** against XML documents.
-   **Key Responsibilities:** Integrates **Monaco editor for XML and XPath editing**. Allows users to **upload XML files or select from sample XML events**. Computes and displays **XPath for selected XML nodes** (unique and generic forms). Provides syntax highlighting, autocompletion, and tokenization for XPath. **Evaluates XPath expressions** in the context of the selected node and displays results with line numbers. Emits events for closing the builder and updating inner panels.
-   **Core Features:** Uses dual Monaco editors. Supports converting unique XPath to generic. Maps XML lines to XPath.
-   **Core Methods:** `onMonacoInit(editor)`: Initializes XML editor. `onMonacoExpInit(editor)`: Initializes XPath editor. `onFileSelected(event)`: Handles XML file uploads. `evaluateXPathExpression()`: Evaluates XPath and displays results. `getContext(contextType)`: Switches between unique and generic XPath. `getLineNum(nodes)`: Maps XPath results to line numbers. `cancel(ok)`: Closes the builder, optionally setting the selected XPath to the parent form.
-   **Usage:** Used wherever advanced XPath construction, validation, and context-aware selection are required.

**6.4.5. `vertical-menu/` (`vertical-menu.component.ts`)**

-   **Purpose:** Provides a **reusable vertical menu component for node actions** in the policy editor UI.
-   **Key Responsibilities:** Supports **context-sensitive menu items**, node status toggles, and integration with Angular Material dialogs for confirmation. Renders a vertical menu with actions like edit XML, move up/down, show path, and delete. Dynamically configures menu items based on node state and move options. **Emits events for menu actions** (edit, move, show path, delete, trace toggle, status toggle). Integrates with translation service for menu labels. Opens a confirmation dialog for delete actions.
-   **Core Methods:** `initializeMenuItems()`: Sets up menu items based on state/options. `handleMenuAction(event, value)`: Handles actions, including delete confirmation. `handleToggleTraceChange(newValue)`, `handleToggleStatusChange(newValue)`: Emit toggle events.
-   **Usage:** Used by node components (`action`, `condition`, `info`, `default`) to provide a consistent, extensible menu for node-level actions.

**6.4.6. Confirmation Dialogs** Reusable dialogs for prompting user confirmation.

-   **`confirmation-modal/confirmation-modal.component.ts`**: Reusable modal dialog for confirming user actions (e.g., delete, save, etc.). Displays a customizable dialog, emits success/failure events, integrates with Angular Material dialogs and translation service.
-   **`delete-confirmation.component.ts`**: Standard confirmation dialog for deletions. Used by node components (`ConditionNodeComponent`, `DefaultNodeComponent`) and others to confirm delete actions before proceeding.

**6.5. Pseudo-Code View**

**6.5.1. `pseudo-code-view/` (`pseudo-code-view.component.ts`)**

-   **Purpose:** Provides a **virtualized, interactive pseudo-code view** of the policy XML. Allows users to browse, edit, and manage rules and actions in a human-readable format.
-   **Key Responsibilities:** Renders a **virtualized list** of pseudo-code lines representing the policy structure. Supports expand/collapse, selection, and editing of rules and actions. Integrates with XML state, translation, and event services. Handles user actions such as add, edit, delete, and navigation via event emitters and dialogs. Provides advanced scrolling and viewport management for large policies (using Angular CDK virtual scroll) [92, 213, 376.1. `policy-graph/` (`policy-graph.component.ts`)**
-   **Purpose:** **Main component for rendering and managing the policy graph UI**, integrating XML, pseudo-code, and schema views.
-   **Key Responsibilities:** Handles **policy data loading, state management**, and user actions for editing, importing, and exporting policies. Loads and manages the current policy XML and state (via `XmlStateService`). Provides UI for switching between XML editor, pseudo-code, and graph views. Handles **import/export of policy XML files**. Integrates with services for XML state, translation, schema, and variable management. Emits events for expand/collapse, rule creation, and UI state changes. Manages save button status based on XML validation errors. Manages splitter layout state.
-   **Core Features:** Uses Angular event emitters for communication. Provides download and import utilities. Manages loading state (`showLoading`). Integrates with tabset and dialog components. Manages browser cached data on destroy. Handles opening the Namespace Definitions dialog.
-   **Usage:** Used as the **root component** for the policy editor UI, orchestrating all major views and user actions.

**6.6.2. `common-policy/` (`common-policy.component.ts`)**

-   **Purpose:** Provides a base and implementation for displaying and editing a policy in a **split-pane (splitter) layout**, including XML editing and policy data management.
-   **Key Responsibilities:** Extends `SplitterBase` to manage UI toggling/collapsing of panes. Loads and decodes policy data (XML) for editing. Emits close events to parent. Manages policy data using`,`public-api.ts`), the main Angular module (`lib-common.module.ts`), UI constants (`constants/ui-constants.ts`), and utility functions for handling pseudo-code (`utils/sudo_code/sudo-code-util.ts`).
-   **Key Responsibilities:** **Aggregate and re-export all public symbols** from the common library. Defines the common Angular module grouping shared components, directives, and services. Provides **UI-related constants**. Provides **utility functions for processing pseudo-code**.
-   **Usage:** These files are foundational for code reuse, maintainability, and modularity across the entire project.

**6.7.2. `src/classes/flextree.ts`**

-   **Purpose:** Implements a **flexible tree layout algorithm for D3**, allowing for custom node sizing and spacing. Used to compute hierarchical layouts for policy graphs and other tree structures.
-   **Key Responsibilities:** Provides a **D3-compatible layout function** with customizable options (children accessor, node size, spacing). **Wraps D3’s hierarchy** to add flexible features. Computes node positions for rendering hierarchical data.
-   **Core Features:** Allows dynamic configuration and preprocessing options specifically in the browser context**.
-   **Key Responsibilities:** Defines memory page constants. Normalizes file input. Structures preprocessing options for XML and schema files.
-   **Core Features:** Utility to convert file input to a standard format. Interfaces for memory configuration.
-   **Usage:** Imported by services or components that need to preprocess or manage XML/schema files in the browser.

**6.7.4. Event Utilities (`TileEvent`, `TileType`, `event-listener-util.ts`)**

-   **`TileEvent`**: An enumeration representing different types of user interactions or events within the policy editor UI (e.g., ADD, EDIT, DELETE, COLLAPSE). Used to standardize event types passed between components.
-   **`TileType`**: An enumeration representing different types of nodes or components in the policy editor UI (e.g., CONDITION, ACTION, RULE). Used to identify the type of UI element being interacted with.
-   **`event-listener-util (conditions, actions).
-   Edit node properties (via forms).
-   Toggle node status (enabled/trace).
-   Move nodes within the hierarchy.
-   Delete nodes (often with confirmation).

**7.2. Expanding/Collapsing Nested Structures**

A key feature for managing visual complexity is the ability to collapse and expand sections of the graph.

-   Components like `RuleGraphComponent` implement specific logic (`collapseCondition`, `collapseActionGroup`, `collapseActionContainer`) to handle folding/unfolding conditional nodes, action groups, or individual action containers.
-   When collapsed, complex nested nodes are hidden, and an `info-node` or `hidden-node` might be displayed as a placeholder or summary. Expanding restores the detailed view.
-   `ConditionNodeComponent` and `ActionNodeComponent` have UI elements for triggering collapse/expand specific to their content.

**7.3. Form-Based Editing and Data Selection**

When a user chooses to edit a node, a dynamic form is presented (managed by the `EditForm` class and related components).

-   These forms are often structured based on the underlying XML schema.
-   Complex arguments can be edited using specialized builders like `ArgBuilderComponent`.
-   For selecting external data (schema attributes, objects, variables), modal dialogs (browsers) are integrated. Components like `ApplicationSchemaBrowserComponent`, `ObjectBrowserComponent`, and `VariableSelectorComponent` allow browsing and selecting values which are then passed back to the form field.

**84] and the data browser dialogs mentioned above.

**7.5. XML Editor and Graph Synchronization**

-   The `XMLEditorComponent` provides a dedicated raw XML editing interface with syntax highlighting and validation.
-   The XML editor and graph views are synchronized, often via the `XmlStateService`. Edits in one view should ideally update the other.
-   The `GraphFooterComponent` displays validation errors from the XML editor and allows navigating from an error message directly to the corresponding line in the XML or the node in the graph.

**7.6. Zoom and Navigation**

-   The `ZoomHandler` provides interactive zoom and pan capabilities using D3, allowing users to navigate large or complex policy graphs.
-   Specific methods exist to recenter the view on a selected node.

**8. Extensibility and Customization**

The library is designed with extensibility in mind.

-   **New Graph Types/Layouts:** New graph types or layout algorithms can be added by implementing the `Layout` interface and extending relevant base classes like `BaseGraph`.
-   **Node Rendering:** Node rendering can be customized by extending `RenderNodes` or creating new specialized Angular components for specific node types.
-   **Controls and Features:** Additional controls and interactivity can be added by extending `ZoomHandler` or `RuleGraphComponent`.

**9. Special Considerations**

-   **Performance:** D30, 321]. Angular CDK virtual scrolling is used in the pseudo-code view for performance with large lists.
-   **Browser Compatibility:** SVG and `foreignObject` usage, along with careful handling of wheel events to prevent browser zoom, require attention to browser compatibility.
-   **Accessibility:** Custom controls and forms should be made accessible, incorporating ARIA labels and keyboard navigation as needed. The CSS for default node tooltips specifically mentions ensuring visual consistency and accessibility.

**10. File/Component Map**

A comprehensive mapping of files/components to their purpose is available in the provided documentation index. Key entries include:

-   `base-graph.ts`: Foundational graph logic (SVG, XML parsing)5, 324]
-   `action-node/`: Action node component and related files
-   `condition-node/`: Condition node component and related files
-   `default-node/`: Default node component and related files
-   `info-node/`: Info node component and related files
-   `hidden-node/`: Hidden node component and related files
-   `common/`: Shared components, services, utilities, module
-   `policy-editor/` Root Files: Library entry points and main module
-   `src/classes/flextree.ts`: Flextree layout implementation]
-   `vertical-menu/vertical-menu.component.ts`: Reusable vertical menu
-   `policy-graph/policy-graph.component.ts`: Top-level policy container
-   `pseudo-code-view/pseudo-code-view.component.ts`: Pseudo-code view
-   `arg-builder/arg-builder80, 316, 366]`
-   `namespace-definitions/namespace-definitions.component.ts`: Namespace dialog
-   `confirmation-modal/confirmation-modal.component.ts`: Generic confirmation dialog
-   `delete-confirmation.component.ts`: Delete confirmation dialog
-   `XmlUtilityService`: XML parsing/XPath service
-   `XsdParserService`: XSD parsing/validation service
-   `XmlStateService`: XML state management service
-   `PolicyConstants`: UI configuration constants
-   `TileEvent`, `TileType`: UI event and type enumerations

*(This section would ideally be much longer in a 30-page document, detailing more components from the index. The provided detail for components 1-37 in sources112, 122, 291].

-   **Provide more configuration options:** Offering greater flexibility for developers and administrators to configure behavior and appearance.
-   **Add more documentation and usage examples:** Further developing documentation for detailed information and practical examples.

**12. Copyright Information**

This software is subject to the copyright of **Open Text Corporation**. It is confidential and proprietary information, and its use, disclosure, modification, or distribution must be in accordance with the license agreement entered into with Open Text Corporation. Open Text Corporation makes no representations or warranties regarding the suitability of the software.

----------
