# Testes

Há três suítes. Os comandos rodam dentro de `retool/`.

| Comando | O que testa | Precisa de |
| --- | --- | --- |
| `npm test` | Domínio, casos de uso e repositórios, com um **Firestore em memória** (Jest) | Só Node.js |
| `npm run test:coverage` | O mesmo, com relatório de cobertura em `coverage/` | Só Node.js |
| `npm run test:rules` | `firestore.rules`, `storage.rules` e as consultas do Histórico de Ações nos **emuladores** (Jest) | Java 11+ |
| `npm run test:e2e` | Fluxos no navegador contra o app e os emuladores (Playwright, Chromium) | Java 11+ e o navegador do Playwright |

Números em novembro de 2026 (versão 2.11.0):

- `npm test`: 30 suítes e 306 testes;
- `npm run test:rules`: 3 suítes e 204 testes (2 suítes e 182 testes no [modo sem Storage](#banco-fallback-sem-cloud-storage));
- `npm run test:e2e`: 13 testes (12 no modo sem Storage).

## `npm test` — unidade e integração

Configuração: `jest.config.cjs`. Ignora `src/tests/rules/`.

| Pasta | Conteúdo |
| --- | --- |
| `src/tests/domain/` | Matriz de permissões, situação da conta e Convidado, auditoria, solicitações de cargo, senha temporária, propagação da imagem do dispositivo, máquina de estados de reutilização |
| `src/tests/application/` | Fluxos de acesso completos e importação em lote |
| `src/tests/data/` | Repositórios, paginação e filtros do histórico, **cobertura dos índices** do Firestore e Storage |
| `src/tests/utils/` | Validação de arquivos e leitura de valores em reais (`lerValorMonetario`) |
| `src/tests/mocks/firebaseMock.ts` | Firestore em memória: `where`, `orderBy`, `limit`, `startAfter`, contagem e lotes atômicos |

Para usar o mock, importe `../../mocks/firebaseMock` (caminho relativo) **antes** do código testado e chame `resetMockDb()` no `beforeEach`.

## `npm run test:rules` e `npm run test:e2e` — emuladores

Os dois comandos usam `scripts/emuladores.mjs`, que:

- detecta o banco em uso (ver [Banco fallback](#banco-fallback-sem-cloud-storage));
- sobe os emuladores com `firebase emulators:exec` no projeto `demo-retool`;
- roda o Jest (`jest.rules.config.cjs`, em série) ou o Playwright (`playwright.config.ts`);
- no Windows, encerra o processo Java do emulador que sobrar.

| Arquivo | O que cobre |
| --- | --- |
| `src/tests/rules/firestore.rules.test.ts` | Autocadastro, aprovação, cargo, senha temporária, auditoria, operações administrativas e reutilizações (criação pela Engenharia, Hard Saving), inclusive tentativas diretas pela API |
| `src/tests/rules/storage.rules.test.ts` | Envio, leitura e exclusão de imagens e PDFs por cargo |
| `src/tests/rules/historicoAuditoria.consultas.test.ts` | **As 112 combinações de filtros** do Histórico de Ações: resultado, ordem, paginação e total |
| `e2e/acesso.spec.ts` | Login, autocadastro e aprovação, senha temporária, bloqueio, "Esqueci minha senha", histórico de ações |
| `e2e/dispositivos.spec.ts` | Cadastro e busca de dispositivo, importação de planilha, filtros de Código e Descrição da peça |
| `e2e/reutilizacoes.spec.ts` | A Engenharia vê a coluna Hard Saving no Histórico geral |
| `e2e/imagens.spec.ts` | Upload real de imagens e propagação da imagem do dispositivo pelo Nº dispositivo |

Para rodar o E2E pela primeira vez numa máquina, instale o navegador: `npx playwright install chromium`.

> O **emulador não exige índices compostos**, só a nuvem exige. Por isso a cobertura dos índices é verificada por `src/tests/data/repositories/FirestoreAuditLogRepository.indices.test.ts`, dentro do `npm test`.

## Banco fallback sem Cloud Storage

O projeto de fallback (`retool2-ef7be`) está no plano **Spark**, que não tem Cloud Storage. Quando ele é o banco em uso, testar upload de imagens não protege nada, então `scripts/emuladores.mjs` entra no **modo sem Storage**:

- sobe só o emulador do Firestore para as regras;
- pula `storage.rules.test.ts` e `e2e/imagens.spec.ts`;
- avisa no terminal e, no GitHub Actions, no log e no resumo da execução.

Como o banco em uso é detectado:

| Onde | Fonte |
| --- | --- |
| Na sua máquina | `VITE_USE_FALLBACK_DB=true` no `.env` |
| No GitHub Actions | Variável do repositório `VITE_USE_FALLBACK_DB` (*Settings → Secrets and variables → Actions → Variables*). Sem ela, o CI assume `true`, porque a produção usa o fallback hoje |

Para forçar os testes completos uma vez, rode com a variável de ambiente: `VITE_USE_FALLBACK_DB=false npm run test:e2e`. Ao migrar a produção para o banco principal, crie a variável do repositório com `false`.

## CI (GitHub Actions)

`.github/workflows/ci.yml` roda em todo pull request e em todo push na `main`, só com emuladores: nenhum segredo, nenhum acesso ao banco real e nenhum deploy.

| Job | Passos |
| --- | --- |
| `qualidade` | `npm ci`, `npm run typecheck`, `npm run lint`, `npm test`, `npm run build` |
| `regras` | `npm run test:rules` |
| `e2e` | `npm run test:e2e`. Se falhar, publica o relatório do Playwright (com *trace*) como artefato por 7 dias |

A `main` exige os três jobs aprovados para aceitar o merge de um PR.

## Outras verificações

```bash
npm run typecheck   # tipos do app e dos testes E2E
npm run lint        # ESLint
npm run build       # build de produção
```

## Limitações

- Não há testes de componentes React: as telas são validadas pelo E2E e manualmente, de preferência contra os emuladores.
- O ESLint cobre só arquivos `.js`/`.jsx`; os `.ts`/`.tsx` do app passam pelo `typecheck`.

Problemas comuns ao rodar os testes estão em [Solução de Problemas](Solução-de-Problemas).
