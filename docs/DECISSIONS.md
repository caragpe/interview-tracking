# Architectural Decision Log (ADR)

This log documents major technical and architectural decisions with reasoning.

---

## [2025-08-26] — API Framework
**Decision**: Use Nest.JS as the API framework.
**Reason**: Mature, well-documented, encourages best practices that make even small projects more professional and enjoyable to build
**Alternatives Considered**:
- Fastify — faster, but less familiar to team.
- Express — Quick prototypes if simplicity is key

---

## [2025-08-09] — Database Access
**Decision**: Use Prisma ORM with PostgreSQL.
**Reason**: Strong type safety, good developer experience.
**Alternatives Considered**:
- TypeORM — less active community.
- Knex.js — lacks built-in type safety.
