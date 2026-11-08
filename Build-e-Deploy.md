# Build e Deploy

Comandos executados dentro de `retool/`.

## Build de produção

```bash
npm run build
```

Gera `dist/` com o Vite. O build **incorpora as variáveis do `.env`** usado no momento, ou seja, define qual projeto Firebase o site publicado vai usar. O Vite emite dois avisos conhecidos que não impedem o build: pacote maior que 500 kB e *import* dinâmico do datasource.

Para conferir localmente:

```bash
npm run preview
```

## Escolha do projeto

O deploy vai para o projeto do alias `default` (`retool-c25a9`), a menos que você informe `--project`. Se o `.env` usado no build tiver `VITE_USE_FALLBACK_DB=true`, o app usa o projeto `fallback` (`retool2-ef7be`). Nesse caso, **regras, índices e funções precisam ir para o `fallback`**. Veja [Configuração do Ambiente](Configuração-do-Ambiente#projetos-firebase).

A conta logada no CLI precisa ter permissão no projeto:

```bash
npx firebase-tools login:list
```

```bash
npx firebase-tools login:add
```

```bash
npx firebase-tools login:use seu-email@exemplo.com
```

Também é possível escolher a conta em um comando só, com `--account seu-email@exemplo.com`, **sem** os sinais `< >`.

## O que publicar

| Parte | Comando | Observações |
| --- | --- | --- |
| Regras do Firestore | `npx firebase-tools deploy --only firestore:rules --project fallback` | Obrigatório: sem as regras novas, o banco fica sem as proteções descritas em [Segurança](Segurança) |
| Índices | `npx firebase-tools deploy --only firestore:indexes --project fallback` | Levam alguns minutos para ficar prontos (Console → Firestore → Índices) |
| Regras do Storage | `npx firebase-tools deploy --only storage --project default` | Só no projeto principal: o **fallback** está no plano Spark, sem Cloud Storage |
| Hosting | `npx firebase-tools deploy --only hosting` | Publica o `dist/` do último build |

Tudo o que é do banco, de uma vez:

```bash
npx firebase-tools deploy --only firestore:rules,firestore:indexes --project fallback
```

Troque `fallback` por `default` se o `.env` apontar para o projeto principal, e acrescente `storage` à lista.

> **App e regras juntos.** A partir da versão 2.9.0, o app depende das regras novas do Firestore: a Engenharia cria solicitações já em "Em análise (Projetista)", e o Projetista grava o Hard Saving. Publique as regras e o Hosting no mesmo deploy. Com só o app novo, essas duas ações são recusadas; com só as regras novas, o app antigo não cria solicitações. A versão 2.11.0 muda as regras de novo: a solicitação da Engenharia só é aceita com Hard Saving 0 (o app já envia 0).

> O script `npm run deploy` roda `npm run build` e `npx firebase-tools deploy` **sem `--project`**, isto é, publica tudo no `default`. Só use esse script se o app também usar o `default`.

## Depois do deploy

1. Confira os índices no Console até todos aparecerem como ativados.
2. Se o banco estiver vazio, promova a primeira conta de Administração (ver [Usuários, Cargos e Permissões](Usuários-Cargos-e-Permissões#primeira-conta-de-administração)).
3. Abra **Administração → Histórico de ações** e aplique alguns filtros para confirmar os índices.
