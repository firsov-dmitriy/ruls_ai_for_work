# Microfrontends Architecture

## General Principles

- shared behavior should be described once in the central repo
- local repos should not fork common standards without a real reason
- widgets compose, features orchestrate, entities describe domain, shared stays generic

## Boundary Rules

- do not leak DTOs across UI boundaries
- do not keep backend response shape inside components
- do not put domain orchestration in `pages`
- do not turn `shared` into a second business layer

## State Rules

- feature/entity state should live close to the domain
- page components should be thin
- computed UI data should be derived in model or mapper layer when practical

## Microfrontend-Specific Rules

- public widget API should stay small and explicit
- host-specific assumptions should stay near integration boundaries
- routing and shell concerns should not leak everywhere
- styles should survive Shadow DOM and host embedding

## Local Override Policy

Allowed in local repo:

- project-specific API notes
- temporary constraints of a single microfrontend
- known host-integration quirks

Not allowed in local repo:

- copy of the whole shared code style
- duplicated UI-lib rules
- conflicting token usage rules
