---
title: "Testes que não acessam o SQLite: guia completo"
date: "2026-12-13"
category: "curiosidade"
tags: ["testes de software", "SQLite", "depuração", "qualidade de código"]
excerpt: "Seu teste passou verde, você deu deploy, e o bug que o teste deveria ter pego apareceu em produção. Pior: quando você investiga, descobre que o teste nem chegou perto do."
cover: "https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/covers/2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo.jpg"
description: "Entenda por que testes podem passar sem tocar no SQLite e como verificar conexões, fixtures, mocks e consultas para encontrar o problema."
keywords: ["testes de software", "SQLite", "depuração", "qualidade de código", "testes que nao acessam sqlite guia completo"]
targetKeyword: "testes que nao acessam sqlite guia completo"
searchIntent: "informational"
seoFocus: "intenção de busca no titulo, FAQ no fim, internal links, fontes primarias"
weeklySlot: "evergreen-seo"
sourceUrl: "https://dev.to/alexgeorgiev17/testing-bug-reports-that-never-touched-a-sqlite-database-1gak"
origin: "trend"
lang: "pt"
translationKey: "2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo"
---

Seu teste passou verde, você deu deploy, e o bug que o teste deveria ter pego apareceu em produção. Pior: quando você investiga, descobre que o teste nem chegou perto do SQLite. Ele validou uma função, um mock ou um caminho de código que nunca tocou no banco. Esse é um dos falsos positivos mais silenciosos que existem, e ele acontece muito mais do que a gente gosta de admitir.

Quando eu comecei a programar de verdade em 2024, vindo de anos operando o setor comercial de uma loja de varejo, eu carregava um vício: achava que teste que passava era teste que funcionava. Hoje, depois de contribuir com mais de 90 PRs em projetos open source e manter sistemas próprios, eu aprendi que a pergunta certa não é "o teste passou?", mas sim "o teste passou pelo caminho que eu acho que passou?".

## O que significa um teste que nunca acessou o SQLite

<figure>
<img src="https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/media/2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo-fig1.svg" alt="Mapa do artigo" loading="lazy">
<figcaption>Etapas do artigo, na ordem em que o leitor vai encontrar cada ideia.</figcaption>
</figure>

Um teste que não acessa o SQLite é aquele que deveria validar uma operação de banco, mas na prática executa um fluxo alternativo. Pode ser que a função testada nem tenha sido chamada, que uma conexão tenha sido substituída por um mock que retorna dados fixos, ou que a consulta tenha sido interceptada antes de chegar no driver. O teste passa, mas não prova nada sobre a sua camada de dados.

Isso importa porque o objetivo de um teste de integração é validar o contrato entre o seu código e o banco real. Quando esse contrato não é exercitado, você perde a capacidade de detectar erros de SQL, problemas de mapeamento de tipos, conflitos de constraints e até bugs de configuração de conexão. O teste vira um atestado de saúde falso.

## Como identificar o problema

<figure>
<img src="https://raw.githubusercontent.com/ismaeldouglasdev/blog-content/main/posts/media/2026-12-13-testes-que-nao-acessam-o-sqlite-guia-completo-fig2.svg" alt="Resumo rapido" loading="lazy">
<figcaption>Tema central e palavras-chave deste post.</figcaption>
</figure>

O primeiro passo é revisar as fixtures do seu teste. Se você usa um banco em memória, um arquivo temporário ou um banco de teste dedicado, confirme que a configuração aponta para o lugar certo. Um erro comum é o teste usar um banco diferente do que o código de produção usa, o que faz o teste passar sem nunca validar o schema real.

Depois, olhe os caminhos de execução. O teste chama a função que você acha que chama? Em projetos com injeção de dependência, é fácil o teste injetar um repositório fake sem perceber. Em Python, um patch mal feito no módulo errado pode silenciar a consulta inteira. Em JavaScript, um jest.mock no caminho errado faz o mesmo estrago.

## Causas comuns

A causa mais comum é o teste que não chama o código esperado. Pode ser um erro de importação, uma função renomeada ou um caminho condicional que nunca é atingido. A segunda causa é a conexão apontando para outro banco, como um SQLite em memória quando o código espera um arquivo, ou vice-versa. A terceira é o uso excessivo de mocks que substituem a consulta inteira por um retorno fixo. A quarta é a verificação insuficiente: o teste executa a função, mas não valida que o dado foi realmente persistido, então qualquer erro silencioso passa batido.

## Diagnóstico passo a passo

Para confirmar que o teste acessou o SQLite, comece verificando qual arquivo de banco está sendo usado. Adicione um log ou um print do caminho da conexão antes de executar o teste. Depois, observe as consultas. Se você usa SQLite, pode habilitar o rastreamento com `PRAGMA` ou usar um wrapper que loga cada execução. Uma forma mais direta é inserir uma verificação explícita: antes do assert final, faça uma consulta manual ao banco e confirme que o dado existe.

Execute o teste isoladamente, sem a suíte inteira. Isso elimina interferência de fixtures compartilhadas ou estado global. Se o teste passa sozinho, mas falha na suíte, o problema é de isolamento. Se passa sozinho e mesmo assim não acessa o banco, o problema é de configuração ou mock.

## Como corrigir

A correção começa por ajustar as fixtures e a configuração para que o teste use exatamente o mesmo tipo de banco que a produção. Se você usa SQLite em arquivo na produção, use arquivo no teste, não `:memory:`. Se usa PostgreSQL, suba um container Docker com a mesma imagem.

Depois, valide os efeitos no banco. Não confie só no retorno da função. Faça uma consulta de verificação e compare o estado real com o esperado. Por fim, separe testes unitários de testes de integração. Testes unitários podem usar mocks à vontade, mas testes de integração devem tocar o banco de verdade. Misturar os dois no mesmo arquivo cria confusão e facilita falsos positivos.

## Boas práticas para evitar falsos positivos

Uma prática que adotei nos meus projetos, como o [Plexo](https://ismaeltech.com/projetos/plexo) que usa API REST Python com banco relacional, foi criar uma fixture que sempre aponta para um banco temporário real, nunca para um mock. Isso força o teste a passar pelo driver SQLite de verdade. Outra prática é usar uma flag de ambiente para desabilitar mocks em testes de integração, garantindo que nenhum patch silencie a consulta.

Em Python, um exemplo conceitual de verificação explícita seria:

```python
def test_insert_user(db_path):
    repo = UserRepository(db_path)
    repo.insert({"name": "Maria"})
    with sqlite3.connect(db_path) as conn:
        row = conn.execute("SELECT name FROM users WHERE id = 1").fetchone()
    assert row == ("Maria",)
```

Em JavaScript, algo similar com better-sqlite3:

```js
test("insert user persists to sqlite", () => {
  const db = new Database(":memory:");
  const repo = new UserRepository(db);
  repo.insert({ name: "Maria" });
  const row = db.prepare("SELECT name FROM users WHERE id = 1").get();
  expect(row.name).toBe("Maria");
});
```

Note que a verificação final consulta o banco diretamente, não confia no retorno do repositório. Isso garante que a consulta foi executada e o dado foi persistido.

## FAQ

**Como saber se um teste realmente acessou o SQLite?** Adicione um log de consulta ou faça uma verificação explícita consultando o banco após a operação. Se você não consegue provar que o dado foi persistido, o teste não acessou o banco.

**Mocks podem esconder esse problema?** Sim. Um mock de repositório ou de driver substitui a consulta inteira por um retorno fixo, fazendo o teste passar sem tocar no SQLite. Use mocks apenas em testes unitários, nunca em testes de integração.

**Como testar consultas sem acessar o SQLite?** Não dá. Se o objetivo é validar a camada de dados, o acesso ao banco é obrigatório. Se você quer testar lógica de negócio pura, extraia essa lógica para uma função separada e teste ela isoladamente, sem banco.

**Quando usar banco em memória?** O SQLite em memória (`:memory:`) é rápido e limpa o estado sozinho, mas esconde problemas de locking e performance de I/O de disco. Use para testes de unidade que exigem persistência temporária, mas mantenha um conjunto de testes apontando para um arquivo ou container para garantir que seu sistema funciona no ambiente real.

## Links internos sugeridos
Para aprofundar em testes e bancos de dados, confira outros guias do blog sobre testes automatizados e depuração. Se você curte ver como isso se aplica na prática, dá uma olhada nos meus projetos em [ismaeltech.com](https://ismaeltech.com), onde aplico essas práticas em sistemas full-stack.

## Fontes
- [Testing Bug Reports That Never Touched a SQLite Database - Dev.to](https://dev.to/alexgeorgiev17/testing-bug-reports-that-never-touched-a-sqlite-database-1gak)
- [SQLite Documentation: In-Memory Databases](https://www.sqlite.org/inmemorydb.html)
- [Pytest Documentation: Fixtures](https://docs.pytest.org/en/stable/fixture.html)
- [Jest Documentation: Mock Functions](https://jestjs.io/docs/mock-function-api)
- [Martin Fowler: UnitTest](https://martinfowler.com/bliki/UnitTest.html)

## Takeaways
- Valide sempre o caminho do arquivo de banco no setup do teste; arquivos temporários vazios são um clássico.
- Evite mocks excessivos na camada de dados; se o teste é de integração, ele deve bater no disco.
- Separe lógica de negócio da lógica de persistência para testar a regra de negócio sem precisar de banco.
- Banco em memória é útil para velocidade, mas não substitui testes em arquivo real para validar I/O e locking.
- Logs e verificações explícitas de estado pós-operação são suas melhores ferramentas para provar que o teste funcionou de verdade.
