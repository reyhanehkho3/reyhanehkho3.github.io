---
title: lint
publish: true
date created: 2026-12-02
tags:
  - Sah
flashcards:
  q-qqj3: { nid: 1797764572558, hash: jqbn4rx8, sync: 9fjc8nv9 }
  q-ymkz: { nid: 1797764572607, hash: hz4kk5w3, sync: 32893b36 }
  q-jkxr: { nid: 1797764572670, hash: ezkminyk, sync: t9kard38 }
  q-rtrr: { nid: 1797764572743, hash: ffqkj8z8, sync: b39rudb6 }
---
## Lint #card

**Linting** is the process of checking your code for potential problems, style issues, and common mistakes without running the application.

A **linter** is a tool that performs these checks automatically.

For example, a linter might detect:

- Unused variables.
    
- Missing or incorrect imports.
    
- Variables that are declared but never used.
    
- Code that does not follow your project's coding conventions.
    
- Potential bugs, such as using a variable before it is defined.
^q-qqj3
    

## ESLint #card

**ESLint is a popular linter for JavaScript and TypeScript.**

It analyzes your code and reports problems based on a set of rules.

> [!example] Example
> Consider this JavaScript code:
>
> ```
> const username = "Reyhaneh";
>
> console.log(userName);
> ```
>
> The variable is named `username`, but the code tries to use `userName`.
>
> JavaScript is case-sensitive, so these are two different names.
>
> ESLint can detect this mistake and report that `userName` is not defined.

**How does ESLint work?**

You can run ESLint from your terminal:

```
pnpm exec eslint .
```

This tells ESLint to check the files in the current project directory.

It reports problems it finds, including the file and line where they occur.

You can also configure ESLint to automatically fix some problems:

```
pnpm exec eslint . --fix
```

For example, ESLint may automatically fix certain formatting issues or remove unnecessary code, depending on your configuration.

However, it cannot automatically fix every problem.
^q-ymkz

## ESLint vs. Prettier #card

Both tools help keep your code clean, but they have different purposes.

|ESLint|Prettier|
|---|---|
|Finds potential bugs and code quality issues|Formats code consistently|
|Checks rules such as unused variables|Handles indentation, spacing, and line breaks|
|Can report or fix certain problems|Automatically formats code|

For example, ESLint might tell you that a variable is never used, while Prettier might automatically adjust the indentation of your code.
^q-jkxr

## Why ESLint Is Useful in a Team #card

Imagine several developers are working on the same Node.js project.

Without a linter, developers might write code using different conventions or accidentally introduce common mistakes.

With ESLint, everyone follows the same configured rules.

You can also run ESLint automatically before committing code or as part of a CI/CD pipeline, so problems are detected before changes are merged.

**In short:** Linting is the process of checking code for potential issues. ESLint is a tool that performs this process for JavaScript and TypeScript.


---
[[Backend]]
[[TypeScript]]
^q-rtrr
