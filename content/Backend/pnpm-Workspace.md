---
title: pnpm Workspace
publish: true
date created: 2026-11-29
tags:
  - Sah
  - backend
---
A **pnpm Workspace** allows you to manage multiple related projects or packages inside a single repository.

Instead of having a separate repository for each project, you can keep several projects together and manage their dependencies using `pnpm`.

This approach is commonly used in **Monorepos**.

## **1. Why do we need it?**

Imagine you are developing an application with three separate parts:

```
my-project/
├── frontend/
├── backend/
└── shared/
```

- `frontend`: The user interface.
    
- `backend`: The server and API.
    
- `shared`: Code that both frontend and backend use.
    

Without a workspace, each project manages its dependencies independently.

With a pnpm Workspace, you can manage all three projects together.

## **2. How does it work?**

pnpm uses a file called `pnpm-workspace.yaml` to identify which directories belong to the workspace.

Example:

```
packages:
  - "frontend"
  - "backend"
  - "shared"
```

Your project structure would look like this:

```
my-project/
├── pnpm-workspace.yaml
├── package.json
├── pnpm-lock.yaml
├── frontend/
│   └── package.json
├── backend/
│   └── package.json
└── shared/
    └── package.json
```

Each package can have its own `package.json` and dependencies.

## **3. What are its advantages?**

- **Shared dependencies:** Manage dependencies across multiple packages.
    
- **Code reuse:** Packages can use code from other packages in the same workspace.
    
- **Centralized management:** Install dependencies and run scripts from the workspace root.
    
- **One lockfile:** Dependencies are tracked in a single `pnpm-lock.yaml`.
    
- **Easier maintenance:** Manage related projects in one repository.
    

## **4. Useful commands**

|Command|Purpose|
|---|---|
|`pnpm install`|Install dependencies for all workspace packages|
|`pnpm --filter frontend dev`|Run the `dev` script in the frontend package|
|`pnpm --filter backend test`|Run tests in the backend package|
|`pnpm add lodash --filter frontend`|Add lodash to the frontend package|

## **5. Relationship between pnpm Workspace and Monorepo**

These two concepts are related but not identical:

- **Monorepo:** A repository containing multiple projects or packages.
    
- **pnpm Workspace:** A pnpm feature that helps manage multiple packages within a repository.
    

In simple terms:

A Monorepo is the project structure, while a pnpm Workspace is one way to manage that structure.



---
[[Backend]]