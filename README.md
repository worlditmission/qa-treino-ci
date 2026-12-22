# qa-treino-ci

Repositório de treino da World IT Mission. Serve para ver, com calma, o que o CI mostra quando um teste passa e quando um teste falha.

O projeto é o exemplo que o próprio Playwright cria na instalação. São dois testes, que rodam em três navegadores: Chromium, Firefox e WebKit. No total, 6 rodadas de teste. Eles visitam só a página pública https://playwright.dev/.

## O que olhar na aba Actions

| Envio | O que mudou em `example.spec.ts` | Resultado esperado |
|---|---|---|
| Primeiro | nada, é o exemplo original | verde |
| Segundo | na linha que confere o título, `Playwright` virou `Padaria` | vermelho, de propósito |
| Terceiro | a palavra voltou a ser `Playwright` | verde |

No envio vermelho, procure três coisas no registro: o nome do teste, o esperado e o recebido.

No CI, cada teste que falha é repetido mais duas vezes. Por isso o mesmo erro aparece três vezes em cada navegador, com `Retry #1` e `Retry #2`. Basta ler o primeiro.

O site é de outra equipe. Se ele sair do ar, o teste fica vermelho sem ninguém ter mexido no código.

## Rodar no seu computador

Você precisa do Node 22, 24 ou 26. No terminal, dentro da pasta:

```
npm ci
npx playwright install
npx playwright test
```

Para rodar só um arquivo:

```
npx playwright test example
```

Para abrir o relatório:

```
npx playwright show-report
```

Para sair do relatório e voltar ao terminal, aperte Ctrl + C.

## Onde está cada coisa

- `tests/example.spec.ts`: os dois testes.
- `playwright.config.ts`: as configurações.
- `.github/workflows/playwright.yml`: a lista de passos que o GitHub segue a cada envio. Ele só tem permissão para ler o código.

Não há senhas nem dados pessoais aqui. Não coloque nenhum.

## Licença

MIT, no arquivo `LICENSE`. O teste de exemplo, a configuração e a base do arquivo do CI vêm do instalador do Playwright, da Microsoft, com licença [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).
