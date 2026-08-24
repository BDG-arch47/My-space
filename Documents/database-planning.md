# Perspective — Database Planning

## Purpose

The database stores the information needed to make Perspective work.

It will store users, interests, discussions, perspectives,
replies, and saved discussions.

---

# 1. Users

A user needs an account to participate in discussions.

## User information

- User ID
- Username
- Email
- Password
- Bio
- Created date

Example:

User
├── ID: 1
├── Username: alex
├── Email: alex@example.com
├── Bio: "Interested in different perspectives."
└── Created: 2026-08-24

---

# 2. Interests

Interests are topics users can choose when creating their account.

Initial interests:

- Relationships
- Family
- Career
- Money
- Education
- Psychology
- Personal Growth
- Society

Each interest has:

- Interest ID
- Name

---

# 3. User Interests

A user can select multiple interests.

An interest can belong to multiple users.

Example:

Alex → Relationships
Alex → Career
Alex → Psychology

This creates a many-to-many relationship between Users
and Interests.

---

# 4. Discussions

A discussion represents a real-life problem, situation,
question, dilemma, or experience shared by a user.

A discussion contains:

- Discussion ID
- User ID
- Category
- Discussion type
- Title
- Situation
- Question
- Created date

Example:

Title:
"Should I confront my best friend?"

Type:
Dilemma

Category:
Relationships

Situation:
"My best friend and I have been close for years..."

Question:
"Should I talk to them or give them space?"

---

# 5. Perspectives

A perspective is someone's response to a discussion.

A perspective belongs to:

- One discussion
- One user

A perspective contains:

- Perspective ID
- Discussion ID
- User ID
- Content
- Created date

Example:

Discussion
    ↓
Perspective
    ↓
"This situation happened to me too.
I think you should talk to them."

---

# 6. Replies

A reply is a response to a perspective.

A reply belongs to:

- One perspective
- One user

A reply contains:

- Reply ID
- Perspective ID
- User ID
- Content
- Created date

For the MVP, replies will only have one level.

Discussion
│
├── Perspective
│   ├── Reply
│   └── Reply
│
└── Perspective

---

# 7. Saved Discussions

Users can save discussions they want to return to later.

A user can save many discussions.

A discussion can be saved by many users.

This creates another many-to-many relationship.

Example:

Alex → saves → Discussion 15
Alex → saves → Discussion 21

Jordan → saves → Discussion 15

---

# 8. Relationships

## User → Discussions

One user can create many discussions.

One discussion belongs to one user.

Relationship:

User 1 → Many Discussions

---

## Discussion → Perspectives

One discussion can have many perspectives.

One perspective belongs to one discussion.

Relationship:

Discussion 1 → Many Perspectives

---

## Perspective → Replies

One perspective can have many replies.

One reply belongs to one perspective.

Relationship:

Perspective 1 → Many Replies

---

## User ↔ Interests

A user can have many interests.

An interest can belong to many users.

Relationship:

Many Users ↔ Many Interests

This requires a User Interests relationship.

---

## User ↔ Saved Discussions

A user can save many discussions.

A discussion can be saved by many users.

Relationship:

Many Users ↔ Many Discussions

This requires a Saved Discussions relationship.

---

# 9. Initial Database Structure

Users
    │
    ├── User Interests ──→ Interests
    │
    ├── Discussions
    │       │
    │       └── Perspectives
    │               │
    │               └── Replies
    │
    └── Saved Discussions ──→ Discussions

---

# 10. Important Rules

## Users

- Username must be unique
- Email must be unique
- Password must never be stored as plain text

## Discussions

- Title is required
- Situation is required
- Question is required
- Category is required
- Discussion type is required

## Perspectives

- Content is required
- A perspective must belong to a discussion

## Replies

- Content is required
- A reply must belong to a perspective

## Saved Discussions

- A user should not save the same discussion multiple times