# ORCA Framework - Detailed Methodology

## Overview
ORCA is the core methodology of Object-Oriented UX (OOUX). It provides a systematic approach to designing digital systems by focusing on objects first, then their relationships, calls-to-action, and attributes.

## The ORCA Process

### 1. Objects (O)
**Definition:** Objects are the "things" in your system - the nouns that represent real-world or conceptual entities.

**How to Identify Objects:**
- Look for nouns in user stories and requirements
- Identify what users interact with or care about
- Consider what needs to persist in the system
- Ask: "What are the core entities in this domain?"

**Object Naming:**
- Use singular nouns (e.g., "User" not "Users")
- Be specific and concrete
- Avoid verbs or actions
- Use domain language that stakeholders understand

**Examples:**
- E-commerce: Product, Order, Customer, Cart, Review
- Social Media: Post, User, Comment, Group, Message
- Project Management: Task, Project, Team, Milestone, Document

**Core vs. Supporting Objects:**
- **Core Objects:** Central to the system's purpose (e.g., Product in e-commerce)
- **Supporting Objects:** Enable core objects to function (e.g., Category, Tag)

---

### 2. Relationships (R)
**Definition:** How objects connect to and interact with each other.

**Relationship Types:**

**One-to-One (1:1)**
- One instance of Object A relates to exactly one instance of Object B
- Example: User → Profile (each user has one profile)

**One-to-Many (1:M)**
- One instance of Object A relates to multiple instances of Object B
- Example: User → Posts (one user creates many posts)

**Many-to-Many (M:M)**
- Multiple instances of Object A relate to multiple instances of Object B
- Example: Students ↔ Courses (students take many courses, courses have many students)

**Relationship Mapping:**
- Draw connections between objects
- Label the relationship (e.g., "creates," "belongs to," "contains")
- Indicate cardinality (1:1, 1:M, M:M)
- Consider bidirectional relationships

**Questions to Ask:**
- What objects does this object depend on?
- What objects depend on this object?
- Can this object exist independently?
- What happens to related objects when this object is deleted?

---

### 3. Calls-to-Action (CTAs)
**Definition:** Actions users can perform on objects. These become your system's functionality.

**CTA Categories:**

**CRUD Operations:**
- **Create:** Add new instances (e.g., "Create Post")
- **Read:** View or access (e.g., "View Profile")
- **Update:** Modify existing (e.g., "Edit Task")
- **Delete:** Remove instances (e.g., "Delete Comment")

**Object-Specific Actions:**
- Actions unique to the object's purpose
- Example for Post: Publish, Archive, Share, Pin
- Example for Order: Place, Cancel, Refund, Track

**Relationship Actions:**
- Actions that affect relationships between objects
- Example: Follow User, Join Group, Add to Cart, Assign Task

**CTA Design Principles:**
- Use action verbs (Create, Edit, Delete, Send, etc.)
- Be specific to the object context
- Consider user permissions and roles
- Think about state changes (Draft → Published)

**Questions to Ask:**
- What can users do with this object?
- What states can this object be in?
- Who can perform which actions?
- What triggers state changes?

---

### 4. Attributes (A)
**Definition:** The properties, metadata, and characteristics that describe an object.

**Attribute Types:**

**Core Attributes:**
- Essential properties that define the object
- Example for User: email, username, password

**Descriptive Attributes:**
- Additional information about the object
- Example for Product: description, color, size, weight

**System Attributes:**
- Metadata managed by the system
- Example: created_at, updated_at, id, status

**Relational Attributes:**
- Foreign keys and references to other objects
- Example: author_id, category_id, parent_id

**Computed Attributes:**
- Derived from other attributes or relationships
- Example: total_price (sum of line items), age (from birth_date)

**Attribute Properties:**
- **Data Type:** String, Number, Boolean, Date, etc.
- **Required:** Is it mandatory?
- **Unique:** Must it be unique across instances?
- **Default Value:** What's the initial value?
- **Validation Rules:** What constraints apply?

**Questions to Ask:**
- What information do we need to store about this object?
- What do users need to see about this object?
- What helps identify or differentiate instances?
- What changes over time vs. stays constant?

---

## ORCA in Practice

### Step-by-Step Workflow

**Step 1: Object Discovery**
1. Review requirements and user stories
2. List all potential objects (nouns)
3. Eliminate duplicates and synonyms
4. Categorize as core or supporting
5. Validate with stakeholders

**Step 2: Relationship Mapping**
1. Create an object map or diagram
2. Draw connections between related objects
3. Label each relationship
4. Define cardinality (1:1, 1:M, M:M)
5. Identify parent-child hierarchies

**Step 3: CTA Definition**
1. For each object, list possible actions
2. Categorize by CRUD and custom actions
3. Consider user roles and permissions
4. Map CTAs to user workflows
5. Prioritize based on user needs

**Step 4: Attribute Specification**
1. List all properties for each object
2. Define data types and constraints
3. Identify required vs. optional
4. Mark system-managed attributes
5. Document validation rules

---

## OOUX Design Patterns

### Pattern 1: Nested Objects
Objects that contain or are composed of other objects.
- Example: Order contains LineItems, which reference Products

### Pattern 2: Object States
Objects that transition through different states.
- Example: Task (To Do → In Progress → Done)

### Pattern 3: Object Hierarchies
Parent-child relationships forming trees.
- Example: Category → Subcategory → Product

### Pattern 4: Object Aggregation
Objects that summarize or aggregate other objects.
- Example: Dashboard aggregates metrics from multiple objects

---

## Benefits of ORCA

1. **Clarity:** Everyone speaks the same language about the system
2. **Consistency:** Objects map directly to database tables and UI components
3. **Scalability:** Easy to add new objects or extend existing ones
4. **Maintainability:** Changes to objects are localized and predictable
5. **Communication:** Bridges gap between designers, developers, and stakeholders

---

## Common Mistakes to Avoid

1. **Action Objects:** Don't make actions into objects (e.g., "Login" is not an object)
2. **Vague Objects:** Avoid generic names like "Item" or "Thing"
3. **Missing Relationships:** Every object should relate to at least one other object
4. **Attribute Overload:** Don't add attributes that should be separate objects
5. **Ignoring State:** Consider how objects change over time
6. **Skipping Validation:** Always validate your object model with real use cases

---

## Tools and Techniques

### Object Mapping
- Use whiteboards or digital tools (Miro, FigJam)
- Create visual diagrams showing objects and relationships
- Use color coding for object types

### CTA Matrices
- Create tables mapping objects to their CTAs
- Include role-based permissions
- Document state transitions

### Attribute Schemas
- Use structured formats (JSON, YAML)
- Document data types and constraints
- Include examples for clarity

---

## Integration with Development

### Database Schema
- Objects → Tables
- Attributes → Columns
- Relationships → Foreign Keys / Junction Tables

### API Design
- Objects → Resources/Endpoints
- CTAs → HTTP Methods (GET, POST, PUT, DELETE)
- Attributes → Request/Response Fields

### UI Components
- Objects → Component Types
- CTAs → Buttons, Forms, Actions
- Attributes → Form Fields, Display Properties

---

## Further Reading

- Focus on objects before features
- Let user needs drive object discovery
- Iterate and refine your object model
- Validate with real-world scenarios
- Keep the model simple and understandable
