---
title: "Testing Without SQLite: A Complete Guide"
date: "2026-12-13"
category: "curiosidade"
tags: ["testes de software", "SQLite", "depura\u00e7\u00e3o", "qualidade de c\u00f3digo"]
excerpt: "Your test passed green, you deployed, and the bug the test was supposed to catch showed up in production. Worse: when you investigate, you find out the test never even got"
cover: "https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/covers/2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo.jpg"
lang: "en"
translation_of: "2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo"
translationKey: "2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo"
---
Your test passed green, you deployed, and the bug the test was supposed to catch showed up in production. Worse: when you investigate, you find out the test never even got close to SQLite. It validated a function, a mock, or a code path that never touched the database. That's one of the quietest false positives out there, and it happens far more often than we like to admit.

When I started actually programming in 2024, coming from years of running the commercial side of a retail store, I carried a bad habit: I assumed a passing test was a working test. Today, after contributing to over 90 PRs in open source projects and maintaining my own systems, I've learned that the right question isn't "did the test pass?" but rather "did the test go through the path I think it went through?".

## What it means when a test never touches SQLite

<figure>
<img src="https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/media/2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo-fig1.svg" alt="Article map" loading="lazy">
<figcaption>Steps in the article, in the order the reader will encounter each idea.</figcaption>
</figure>

A test that never touches SQLite is one that should validate a database operation but, in practice, runs an alternative flow. The function under test might not even have been called, a connection might have been swapped out for a mock that returns fixed data, or the query might have been intercepted before reaching the driver. The test passes, but it proves nothing about your data layer.

This matters because the goal of an integration test is to validate the contract between your code and the real database. When that contract isn't exercised, you lose the ability to catch SQL errors, type-mapping issues, constraint conflicts, and even connection configuration bugs. The test becomes a false bill of health.

## How to identify the problem

<figure>
<img src="https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/media/2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo-fig2.svg" alt="Quick summary" loading="lazy">
<figcaption>Central theme and keywords of this post.</figcaption>
</figure>

The first step is to review your test fixtures. If you use an in-memory database, a temporary file, or a dedicated test database, confirm that the configuration points to the right place. A common mistake is the test using a different database than the one the production code uses, which makes the test pass without ever validating the real schema.

Next, look at the execution paths. Does the test call the function you think it calls? In projects with dependency injection, it's easy for the test to inject a fake repository without realizing it. In Python, a poorly placed patch on the wrong module can silence the entire query. In JavaScript, a jest.mock on the wrong path does the same damage.

## Common Causes

The most common cause is a test that doesn't call the expected code. It could be an import error, a renamed function, or a conditional path that's never reached. The second cause is the connection pointing to a different database, like an in-memory SQLite when the code expects a file, or vice versa. The third is overusing mocks that replace the entire query with a fixed return value. The fourth is insufficient verification: the test runs the function but doesn't validate that the data was actually persisted, so any silent error goes unnoticed.

## Step-by-Step Diagnosis

To confirm that the test accessed SQLite, start by checking which database file is being used. Add a log or print of the connection path before running the test. Then, observe the queries. If you're using SQLite, you can enable tracing with `PRAGMA` or use a wrapper that logs each execution. A more direct approach is to insert an explicit check: before the final assert, run a manual query against the database and confirm that the data exists.

Run the test in isolation, without the full suite. This eliminates interference from shared fixtures or global state. If the test passes on its own but fails within the suite, the issue is isolation. If it passes on its own and still doesn't access the database, the issue is configuration or mocking.

## How to Fix It

The fix starts by adjusting your fixtures and configuration so the test uses exactly the same type of database as production. If you use a file-based SQLite in production, use a file in tests, not `:memory:`. If you use PostgreSQL, spin up a Docker container with the same image.

Then, validate the effects on the database. Don't rely solely on the function's return value. Run a verification query and compare the actual state against the expected one. Finally, separate unit tests from integration tests. Unit tests can use mocks freely, but integration tests must hit the real database. Mixing the two in the same file creates confusion and makes false positives more likely.

## Best practices for avoiding false positives

One practice I've adopted in my projects, like [Plexo](https://ismaeltech.com/projetos/plexo) which uses a Python REST API with a relational database, was to create a fixture that always points to a real temporary database, never a mock. This forces the test to go through the actual SQLite driver. Another practice is to use an environment flag to disable mocks in integration tests, ensuring that no patch silences the query.

In Python, a conceptual example of explicit verification would be:

```python
def test_insert_user(db_path):
    repo = UserRepository(db_path)
    repo.insert({"name": "Maria"})
    with sqlite3.connect(db_path) as conn:
        row = conn.execute("SELECT name FROM users WHERE id = 1").fetchone()
    assert row == ("Maria",)
```

In JavaScript, something similar with better-sqlite3:

```js
test("insert user persists to sqlite", () => {
  const db = new Database(":memory:");
  const repo = new UserRepository(db);
  repo.insert({ name: "Maria" });
  const row = db.prepare("SELECT name FROM users WHERE id = 1").get();
  expect(row.name).toBe("Maria");
});
```

Note that the final verification queries the database directly, not relying on the repository's return value. This ensures the query was executed and the data was persisted.

## FAQ

**How do I know if a test actually accessed SQLite?** Add a query log or do an explicit check by querying the database after the operation. If you can't prove the data was persisted, the test didn't touch the database.

**Can mocks hide this problem?** Yes. A mock of a repository or driver replaces the entire query with a fixed return value, making the test pass without ever hitting SQLite. Use mocks only in unit tests, never in integration tests.

**How do I test queries without accessing SQLite?** You can't. If the goal is to validate the data layer, database access is mandatory. If you want to test pure business logic, extract that logic into a separate function and test it in isolation, without a database.

**When should I use an in-memory database?** In-memory SQLite (`:memory:`) is fast and cleans up state on its own, but it hides locking issues and disk I/O performance problems. Use it for unit tests that require temporary persistence, but keep a test suite pointing to a file or container to ensure your system works in the real environment.

## Suggested internal links
To dive deeper into testing and databases, check out other blog guides on automated testing and debugging. If you enjoy seeing how this applies in practice, take a look at my projects on [ismaeltech.com](https://ismaeltech.com), where I apply these practices in full-stack systems.

## Sources
- [Testing Bug Reports That Never Touched a SQLite Database - Dev.to](https://dev.to/alexgeorgiev17/testing-bug-reports-that-never-touched-a-sqlite-database-1gak)
- [SQLite Documentation: In-Memory Databases](https://www.sqlite.org/inmemorydb.html)
- [Pytest Documentation: Fixtures](https://docs.pytest.org/en/stable/fixture.html)
- [Jest Documentation: Mock Functions](https://jestjs.io/docs/mock-function-api)
- [Martin Fowler: UnitTest](https://martinfowler.com/bliki/UnitTest.html)

## Takeaways
- Always validate the database file path in the test setup; empty temporary files are a classic pitfall.
- Avoid excessive mocking in the data layer; if it's an integration test, it should hit the disk.
- Separate business logic from persistence logic so you can test the business rule without needing a database.
- In-memory databases are useful for speed, but they don't replace tests on real files to validate I/O and locking.
- Logs and explicit post-operation state checks are your best tools to prove the test actually worked.