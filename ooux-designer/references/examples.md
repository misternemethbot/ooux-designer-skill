# OOUX Examples - Real-World Patterns

## Example 1: E-Commerce System

### Objects
1. **User** - Customer who shops on the platform
2. **Product** - Items available for purchase
3. **Category** - Product classification
4. **Cart** - Shopping basket
5. **Order** - Completed purchase
6. **Review** - Product feedback
7. **Payment** - Transaction record
8. **Address** - Shipping/billing location

### Relationships
- User → Cart (1:1) - Each user has one active cart
- User → Orders (1:M) - User can place multiple orders
- User → Reviews (1:M) - User can write multiple reviews
- User → Addresses (1:M) - User can have multiple addresses
- Cart → Products (M:M) - Cart contains multiple products
- Order → Products (M:M) - Order contains multiple products
- Product → Category (M:1) - Products belong to categories
- Product → Reviews (1:M) - Products have multiple reviews
- Order → Payment (1:1) - Each order has one payment
- Order → Address (M:1) - Orders ship to an address

### CTAs by Object

**User:**
- Register, Login, Logout
- Update Profile, Change Password
- View Order History

**Product:**
- View Details, Search, Filter
- Add to Cart, Add to Wishlist
- Compare Products

**Cart:**
- Add Item, Remove Item, Update Quantity
- Clear Cart, Checkout
- Save for Later

**Order:**
- Place Order, Cancel Order
- Track Shipment, Request Return
- Download Invoice

**Review:**
- Write Review, Edit Review, Delete Review
- Rate Product, Upload Photos
- Mark Helpful

### Key Attributes

**User:**
- id, email, password_hash, username
- first_name, last_name, phone
- created_at, last_login

**Product:**
- id, name, description, sku
- price, sale_price, stock_quantity
- category_id, brand, images[]
- created_at, updated_at

**Order:**
- id, user_id, order_number
- status (pending, processing, shipped, delivered)
- subtotal, tax, shipping_cost, total
- shipping_address_id, billing_address_id
- created_at, shipped_at, delivered_at

---

## Example 2: Task Management System

### Objects
1. **User** - Team member
2. **Project** - Container for related tasks
3. **Task** - Work item
4. **Comment** - Discussion on tasks
5. **Tag** - Label for organization
6. **Attachment** - File associated with task
7. **Team** - Group of users

### Relationships
- Team → Users (M:M) - Teams have multiple members
- Team → Projects (1:M) - Teams own multiple projects
- Project → Tasks (1:M) - Projects contain multiple tasks
- Task → User (M:1) - Tasks assigned to one user
- Task → Comments (1:M) - Tasks have multiple comments
- Task → Tags (M:M) - Tasks can have multiple tags
- Task → Attachments (1:M) - Tasks can have multiple files
- User → Comments (1:M) - Users write multiple comments

### CTAs by Object

**Project:**
- Create, Edit, Delete, Archive
- Add Members, Remove Members
- Set Deadline, Change Status

**Task:**
- Create, Edit, Delete
- Assign, Reassign, Unassign
- Change Status (To Do → In Progress → Done)
- Set Priority, Set Due Date
- Add Subtask, Convert to Project

**Comment:**
- Add Comment, Edit Comment, Delete Comment
- Reply to Comment, Mention User
- React with Emoji

**Tag:**
- Create Tag, Edit Tag, Delete Tag
- Apply to Task, Remove from Task
- Filter by Tag

### Key Attributes

**Project:**
- id, name, description
- team_id, owner_id
- status (active, on_hold, completed)
- start_date, end_date
- created_at, updated_at

**Task:**
- id, title, description
- project_id, assignee_id, creator_id
- status (todo, in_progress, review, done)
- priority (low, medium, high, urgent)
- due_date, completed_at
- estimated_hours, actual_hours
- created_at, updated_at

**Comment:**
- id, content, task_id, user_id
- parent_comment_id (for replies)
- created_at, updated_at, edited

---

## Example 3: Blog Platform

### Objects
1. **Author** - Content creator
2. **Post** - Blog article
3. **Category** - Content classification
4. **Tag** - Keyword label
5. **Comment** - Reader feedback
6. **Media** - Images/videos
7. **Subscriber** - Email list member

### Relationships
- Author → Posts (1:M) - Authors write multiple posts
- Post → Category (M:1) - Posts belong to one category
- Post → Tags (M:M) - Posts can have multiple tags
- Post → Comments (1:M) - Posts have multiple comments
- Post → Media (M:M) - Posts can include multiple media
- Comment → Author (M:1) - Comments written by authors
- Comment → Comment (1:M) - Comments can be nested (replies)
- Subscriber → Categories (M:M) - Subscribers follow categories

### CTAs by Object

**Post:**
- Create Draft, Edit, Delete
- Publish, Unpublish, Schedule
- Feature, Pin to Top
- Share on Social Media

**Author:**
- Register, Login, Update Profile
- View Analytics, Export Data
- Manage Notifications

**Comment:**
- Post Comment, Edit Comment, Delete Comment
- Reply to Comment, Like Comment
- Report as Spam, Flag for Review

**Subscriber:**
- Subscribe, Unsubscribe
- Update Preferences, Confirm Email
- View Subscription History

### Key Attributes

**Post:**
- id, title, slug, content
- author_id, category_id
- status (draft, published, scheduled, archived)
- featured_image, excerpt
- published_at, scheduled_for
- view_count, like_count
- seo_title, seo_description
- created_at, updated_at

**Author:**
- id, username, email, password_hash
- display_name, bio, avatar_url
- social_links (twitter, linkedin, etc.)
- role (admin, editor, contributor)
- post_count, follower_count
- joined_at, last_active

**Comment:**
- id, content, post_id, author_id
- parent_comment_id
- status (pending, approved, spam)
- like_count
- created_at, updated_at

---

## Example 4: Learning Management System (LMS)

### Objects
1. **Student** - Learner
2. **Instructor** - Teacher
3. **Course** - Educational program
4. **Lesson** - Course module
5. **Assignment** - Graded work
6. **Submission** - Student's assignment work
7. **Quiz** - Assessment
8. **Certificate** - Completion credential

### Relationships
- Instructor → Courses (1:M) - Instructors teach multiple courses
- Course → Lessons (1:M) - Courses contain multiple lessons
- Course → Students (M:M) - Students enroll in multiple courses
- Lesson → Assignments (1:M) - Lessons have multiple assignments
- Lesson → Quizzes (1:M) - Lessons have quizzes
- Assignment → Submissions (1:M) - Assignments receive multiple submissions
- Student → Submissions (1:M) - Students submit multiple assignments
- Student → Certificates (1:M) - Students earn certificates
- Course → Certificates (1:M) - Courses award certificates

### CTAs by Object

**Course:**
- Create, Edit, Delete, Duplicate
- Publish, Unpublish, Archive
- Enroll Students, Remove Students
- Preview as Student

**Lesson:**
- Create, Edit, Delete, Reorder
- Add Content (video, text, file)
- Mark as Free Preview
- Lock/Unlock based on Progress

**Assignment:**
- Create, Edit, Delete
- Set Due Date, Set Points
- Grade Submission, Provide Feedback
- Download All Submissions

**Student:**
- Enroll in Course, Drop Course
- Complete Lesson, Submit Assignment
- Take Quiz, Retake Quiz
- Download Certificate

### Key Attributes

**Course:**
- id, title, description, instructor_id
- category, difficulty_level
- price, currency, discount_price
- thumbnail_url, preview_video_url
- enrollment_count, rating_average
- duration_hours, lesson_count
- status (draft, published, archived)
- created_at, updated_at

**Lesson:**
- id, course_id, title, description
- order_number, duration_minutes
- content_type (video, text, quiz)
- video_url, content_text
- is_preview, is_required
- created_at, updated_at

**Submission:**
- id, assignment_id, student_id
- content, file_urls[]
- status (draft, submitted, graded)
- grade, max_points, feedback
- submitted_at, graded_at
- created_at, updated_at

---

## Design Patterns Demonstrated

### Pattern: Object States
- **Post:** draft → published → archived
- **Task:** todo → in_progress → review → done
- **Order:** pending → processing → shipped → delivered
- **Submission:** draft → submitted → graded

### Pattern: Nested Hierarchies
- **Blog:** Category → Post → Comment → Reply
- **LMS:** Course → Lesson → Assignment → Submission
- **Tasks:** Project → Task → Subtask

### Pattern: Many-to-Many Relationships
- **E-commerce:** Products ↔ Categories, Products ↔ Tags
- **Tasks:** Tasks ↔ Tags, Teams ↔ Users
- **LMS:** Students ↔ Courses

### Pattern: User-Generated Content
- Reviews, Comments, Submissions all follow similar patterns:
  - Belong to a parent object
  - Created by a user
  - Have status/moderation
  - Timestamped

### Pattern: Aggregation Objects
- **Cart:** Aggregates products before order
- **Order:** Snapshot of cart at purchase time
- **Certificate:** Aggregates course completion data

---

## Mermaid Diagram Example: E-Commerce

```mermaid
graph LR
    User[User] -->|has one| Cart[Cart]
    User -->|places many| Order[Order]
    User -->|writes many| Review[Review]
    User -->|has many| Address[Address]
    
    Cart -->|contains many| Product[Product]
    Order -->|contains many| Product
    
    Product -->|belongs to| Category[Category]
    Product -->|has many| Review
    
    Order -->|has one| Payment[Payment]
    Order -->|ships to| Address
```

---

## Key Takeaways

1. **Start with Core Objects:** Identify the most important entities first
2. **Map Relationships Early:** Understanding connections prevents redesign
3. **CTAs Drive Features:** Actions become your feature list
4. **Attributes Define Data:** This becomes your database schema
5. **Iterate and Validate:** Test your model against real user scenarios
6. **Keep It Simple:** Don't over-engineer; add complexity only when needed
