---
title: "How to structure automated tests in a growing project"
date: "2026-12-08"
category: "tutorial"
tags: ["tutorial", "desenvolvimento", "boas-praticas"]
excerpt: "There comes a point where the fear of deploying is greater than the desire to implement a new feature, and that is a clear sign that something needs to change. You know how"
cover: "https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/covers/2026-12-08-como-estruturar-testes-automaticos-em-um-projeto-que-cresce.jpg"
lang: "en"
translation_of: "2026-12-08-como-estruturar-testes-automaticos-em-um-projeto-que-cresce"
translationKey: "2026-12-08-como-estruturar-testes-automaticos-em-um-projeto-que-cresce"
---
There comes a point where the fear of deploying is greater than the desire to implement a new feature, and that is a clear sign that something needs to change. You know how it goes: you touch one end, something else breaks, and the manual test that worked yesterday simply fails today. The answer to this chaos isn't just coding more carefully, but rather learning how to structure automated tests in a project that grows sustainably. It's not about having 100% coverage overnight, but about creating a safety net that lets you evolve the software without panic.

When I started digging deeper into code, around 2024, that feeling was constant. In my work with retail, dealing with POS (Point of Sale) systems and inventory integration, a simple failure in product registration can bring down the entire store's operation. Likewise, in open source contributions like the Engram project, where the focus is on security and memory, manually testing every conflict or vulnerability scenario is simply not feasible. The symptom is always the same: the maintenance curve goes up while confidence goes down.

## The test pyramid: how to structure automated tests in a project that grows

<figure>
<img src="https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/media/2026-12-08-como-estruturar-testes-automaticos-em-um-projeto-que-cresce-fig1.svg" alt="Article map" loading="lazy">
<figcaption>Article stages, in the order the reader will encounter each idea.</figcaption>
</figure>

The most efficient way to organize this is by following the test pyramid. The idea is simple: lots of fast unit tests at the base, a moderate number of integration tests in the middle, and a few end-to-end tests at the top. Unit tests verify isolated functions, like calculating a discount or validating a JSON. Integration tests check that these parts talk to each other properly, for example, whether the API connects to the database without errors. End-to-end tests, on the other hand, simulate the real user clicking the "buy" button. If you try to invert this pyramid, focusing only on interface tests, execution time will explode and the test suite will become a bottleneck instead of a help. The key is getting fast feedback: unit tests run in milliseconds, letting you fix errors while the code is still fresh in your mind.

To get started in practice, forget the interface for now. Write a unit test for a critical business rule. Say you have a Python function that applies a discount to a product. The test ensures the math logic and basic validations keep working even if you refactor the entire payment system later.

```python
def calcular_preco_final(preco_base, desconto_percentual):
    if preco_base < 0 or desconto_percentual < 0:
        raise ValueError("Valores não podem ser negativos")
    return preco_base * (1 - desconto_percentual / 100)

# Teste correspondente usando pytest
import pytest

def test_calculo_simples():
    assert calcular_preco_final(100, 10) == 90

def test_valor_negativo():
    with pytest.raises(ValueError):
        calcular_preco_final(-50, 10)
```

Unit testing does not validate database integration, nor does it check whether the front-end sends the correct value. It isolates a unit of code and confirms that it behaves as the contract expects. As the project grows, this layer is the fastest to run and the cheapest to maintain, because it does not depend on external infrastructure.

The next step is integration testing. It spins up real components, like a PostgreSQL database or an HTTP call, and verifies that the parts talk to each other correctly. In my case, when I built the [inventory-service](https://ismaeltech.com/projetos/inventory-service), which syncs a catalog between a POS and a marketplace, the integration tests were the ones that caught the most expensive bugs, like fields that changed names between systems. A unit test would pass, because each function was correct, but the integration failed because of the payload format.

The tip here is not to try to cover everything with integration tests. They are slower and more fragile, because they depend on the environment. The balance that works in most projects I see is: lots of unit tests, some integration tests, and few end-to-end tests.

The first useful test you should write is not the prettiest one; it's the one that protects the business rule that changes the most. At the store where I've worked since 2020, the discount calculation is one of those rules. It changes based on campaigns, loyalty policy, and margin. If I had a test for each variation, the refactor would be smooth. Without a test, every change is a shot in the dark.

A common mistake is trying to write the perfect test before having the code. That stalls progress. Write a simple test that covers the happy path and one error case, like in the example above. Then, when the bug shows up, write a test that reproduces the bug before fixing it. That ensures the same error doesn't come back.

Once you have a minimal test base, the next step is to integrate it into the CI. The pipeline should run the tests on every push and fail the build if something breaks. This creates a quality gate that prevents bad code from entering main. In my workflow, I use GitHub Actions or GitLab CI, depending on the client, and I configure it to run tests in parallel with lint and build. Fast feedback is essential: a test that takes more than five minutes encourages the team not to run it locally, and then the gate loses its purpose.

For small projects, a simple command like `pytest` in the pipeline is enough. When the project grows, you split it into jobs: one for fast tests, another for integration tests that spin up the database via Docker. This keeps the CI fast without sacrificing coverage.

Here's a practical checklist for structuring tests in a growing project:

- Start with a unit test for the most critical business rule.
- Add integration tests only for flows that cross boundaries, such as API and database.
- Set up CI to run tests on every push, before merging.
- Use fixtures and factories to reduce duplication in tests.
- Don't chase 100% coverage; focus on the parts that break most often.

Coverage is a useful metric, but a misleading one. A project can have 90% coverage and still have serious bugs in the untested 10%. What matters is testing what's risky, not what's easy.

Another point I notice in practice is the importance of tests that fail for clear reasons. When a test breaks, the error message should say what happened, not just "assertion error." Use descriptive names in tests and custom messages when needed. This saves hours of debugging.

In the end, structuring tests in a growing project isn't about writing more tests; it's about writing the right tests, at the right layer, and ensuring they run at all times. This turns the fear of refactoring into confidence, and it's that confidence that lets you evolve the code without fear of breaking what already works.

## First useful test: start with what hurts

<figure>
<img src="https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/media/2026-12-08-como-estruturar-testes-automaticos-em-um-projeto-que-cresce-fig2.svg" alt="Quick summary" loading="lazy">
<figcaption>Central theme and keywords of this post.</figcaption>
</figure>

When the project is still small, the temptation is to test everything. In practice, that creates a fragile suite that breaks with every layout or text change. The most efficient path is to start with what actually causes pain. In my experience with [inventory-service](https://ismaeltech.com/projetos/inventory-service), an MVP that syncs catalog and stock between a POS and a marketplace, the first test I wrote wasn't for the interface, it was for the order status conversion rule. That's where errors showed up in production, not in the save button.

A good first test answers a specific question: "if I receive a payload with zero stock, does the system update the listing as paused?" That test doesn't need a database, doesn't need a server, doesn't need anything beyond the pure function that decides that logic. When you isolate that function from the rest of the system, it becomes testable in milliseconds.

## Integração na CI: o teste que não roda não existe

De nada adianta escrever testes se eles não rodam a cada push. A integração contínua é o que transforma uma suíte de testes em uma rede de segurança de verdade. No meu fluxo com projetos pessoais, uso GitHub Actions ou Cloudflare Workers para rodar os testes a cada commit. O importante não é a ferramenta, é a disciplina: se um teste falha, o merge não acontece. Ponto.

Uma coisa que aprendi cedo: a CI não deve rodar apenas os testes unitários. Ela deve rodar também os testes de integração que exigem banco ou serviços externos. Muita gente separa os testes em "rápidos" e "lentos" e acaba ignorando os lentos. Minha sugestão é manter os testes unitários na camada mais rápida e os de integração em um job separado, mas ambos obrigatórios para o merge. Se o teste de integração demora demais, o problema não é o teste, é a arquitetura que acoplou demais o sistema.

## Common mistakes when structuring tests in a growing project

The first mistake I see is testing implementation instead of behavior. Tests that verify how a function was written, rather than what it does, break on every refactor for no real reason. The second mistake is creating too many mocks. When you mock everything, the test passes but the system is still broken. Mocks should be used to isolate boundaries, not to hide coupling.

The third mistake is treating coverage as a goal. Coverage is a diagnostic metric, not an objective. A project with 80% coverage on business functions is worth more than one with 95% spread across getters and setters. The fourth mistake is writing tests after the code is already done. When you write the test before or alongside the implementation, the function's design improves naturally, because you're forced to think about inputs, outputs, and edge cases before coding.

## Checklist for structuring tests in a growing project

- Start with the most critical business rules, not the interface
- Write unit tests for pure functions and integration tests for flows involving databases or APIs
- Set up CI to run everything on every push and block merges on failure
- Use descriptive test names and clear error messages
- Review the suite periodically and remove tests that don't test anything

## Sources

- [Official pytest documentation](https://docs.pytest.org/)
- [Martin Fowler: Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Kent C. Dodds: Testing JavaScript](https://kentcdodds.com/blog/unit-vs-integration-vs-e2e-tests)
- [GitHub Actions Documentation](https://docs.github.com/actions)