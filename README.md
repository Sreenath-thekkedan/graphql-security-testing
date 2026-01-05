# 🔐 GraphQL Security Testing – Broken Access Control (BOLA / IDOR)

## Overview
This repository documents a **GraphQL security testing case study** conducted as part of the **HackerOne BugDB v1 challenge**.
The focus of this project is identifying **Broken Object Level Authorization (BOLA / IDOR)** caused by improper authorization enforcement in GraphQL resolvers.

The detailed technical walkthrough, including screenshots and query analysis, is provided in the accompanying PDF.

---

## Objectives
- Identify GraphQL endpoints
- Assess GraphQL introspection exposure
- Analyse schema relationships and traversal paths
- Test nested GraphQL queries for authorization flaws
- Demonstrate exposure of private objects
- Provide defensive recommendations

---

## Identifying GraphQL Endpoints
Applications using GraphQL commonly expose endpoints such as:

- /graphql
- /api/graphql
- /graphql/api
- /api

GraphQL typically uses a **single endpoint** and accepts requests via JSON bodies containing `query`, `mutation`, and `variables`.

---

## Core GraphQL Concepts (Security Context)

### Schema
Defines all queries, mutations, object types, fields, and relationships.
If publicly accessible, it provides attackers with a **complete backend blueprint**.

### Queries
Used to retrieve data. Missing authorization checks can result in sensitive data exposure.

### Mutations
Used to create, update, or delete data. Weak controls may allow unauthorised data modification.

### Subscriptions
Enable real-time communication and must be authenticated and rate-limited.

---

## GraphQL Introspection Risk
GraphQL introspection allows clients to query the schema itself.
If enabled in production, it exposes internal API structure and object relationships.

In this challenge, introspection returned the complete schema, including sensitive traversal paths.

---

## Schema Analysis
Schema analysis revealed:
- Objects containing a `private: Boolean` flag
- Nested relationships between `Users` and `Bugs`
- Traversal paths that bypassed expected access controls

Schema visualisation was performed using a GraphQL visualizer.

---

## Vulnerability: Broken Access Control (BOLA / IDOR)
Through nested GraphQL queries, **objects marked as `private: true` were returned to unauthorised users**, including sensitive fields.

This represents **Broken Object Level Authorization (BOLA / IDOR)**.

> A `private` flag is not a security control unless enforced server-side.

---

## Defensive Recommendations
- Enforce object-level authorization in all resolvers
- Apply field-level authorization for sensitive fields
- Restrict or disable introspection in production
- Implement query depth and complexity limits
- Monitor GraphQL traversal and enumeration patterns

---

## Blue Team Detection
Monitor GraphQL APIs for:
- Deeply nested queries
- Enumeration-style access
- Anonymous requests accessing sensitive fields
- Abnormally large response payloads

Log:
- User identity or anonymous access
- Query depth and complexity
- Resolver execution behaviour

---

## Key Takeaway
If private data is returned to an unauthorised user, access control is broken.

GraphQL security must be **explicitly enforced at every resolver**.

---

## Documentation
📄 **GraphQL_Security_Testing_Broken_Access_Control.pdf**  
Contains screenshots, schema output, query analysis, and evidence.

---

## References
- http://nathanrandal.com/graphql-visualizer/
- https://ctf.hacker101.com/ctf
