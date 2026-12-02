# Original Interview Assignment — Preserved Constraints

This document records the requirements stated in the supplied two-page “Technical Interview Task: Secure Note-Taking Application”. These are mandatory unless the task owner explicitly changes them.

## Application overview

- Build a simple REST API accompanied by a functional frontend.
- Frontend visual style is not a priority; focus on functionality and integration.
- Core objective: note-taking platform with secure authentication and role-based access control.

## Roles and permissions

### User
- Create own notes.
- Update own notes.
- Delete own notes.
- View a list of own notes.

### Admin
- Inherits all User capabilities.
- Add users.
- Remove users.
- Update users.
- List all users.
- View everyone's notes.

## Required technologies

- Database: MongoDB with Mongoose.
- Authentication: JWT.
- Security: secure password hashing.

## Database indexing and API optimization

- Use Mongoose `schema.index()` to define indexes visibly in code.
- Implement pagination for all REST API list operations.
- Create appropriate indexes for list operations, including a user listing their notes and an admin listing users.
- Ensure GET operations, including fetching a user profile or a specific note, are supported by indexes where required by the query pattern.
- Do not create unnecessary indexes. Only create indexes strictly required to support the described queries and aggregations.

## Aggregation scenario 1 — Group by interests

- User profiles contain an interests list, for example `['chess', 'reading']`.
- Provide a view of users grouped by interests.
- Use exactly one `collection.aggregate()` call.
- Do not use any other methods for this operation.

## Aggregation scenario 2 — User posts with `$lookup`

- Users can write posts.
- Posts are stored in a separate Posts collection.
- Posts are visible to everyone.
- Retrieve all posts belonging to a particular user.
- Use a single aggregation pipeline containing a `$lookup` stage.

## Critical constraints

- Do not create unnecessary indexes.
- Do not use templates.
- Do not spend time polishing the frontend; this is a backend-focused task.
- Learn and correctly implement indexing and aggregation.

## Interpretation notes

- The brief does not prescribe a frontend framework, backend framework, cloud provider, Redis, microservices, a specific JWT refresh-token design, or numeric traffic/SLO targets. Those are architecture decisions to be proposed and approved, not assignment facts.
- The deployment choice in this package (Vercel + Render + Atlas) is the user's selected hosting direction.
- Additional security and operational controls may be added if they preserve the mandatory assignment behavior.

## Owner-approved change (2026-12-03)

The owner explicitly approved replacing the original public-post visibility rule for this application:

- Posts belong to exactly one admin-created interest group.
- User and Admin accounts may join/leave existing groups through profile interests.
- Only group members may read that group's posts; Admin may read every group as an approved moderation bypass.
- Users may publish only into a group they belong to.
- Existing posts without a group remain stored but are excluded from group feeds and are treated as archived/unassigned.
- The required single `$lookup` aggregation for posts by user remains, but its results are authentication- and membership-filtered.

This approved application-specific behavior supersedes only the original assignment's “Posts are visible to everyone” clause. The original brief above remains preserved for traceability.
