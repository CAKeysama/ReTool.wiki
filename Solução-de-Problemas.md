# Solução de Problemas

Problemas já encontrados no projeto e como resolver. Os comandos rodam dentro de `retool/`.

## Ambiente

### Comandos do npm falham com "Cannot find module" ou "vite não é reconhecido"

- **Causa:** as dependências não foram instaladas.
- **Correção:** `npm install` em `retool/`. Para as Cloud Functions, `npm --prefix functions install`; os scripts de emulador fazem isso sozinhos.

### Tela em branco com erro do Firebase no console (ex.: `auth/invalid-api-key`)

- **Causa:** `retool/.env` ausente ou incompleto.
- **Correção:** `cp .env.example .env` e preencha os valores do projeto. Ver [Configuração do Ambiente](Configuração-do-Ambiente#variáveis-de-ambiente).

### O app parece usar outro banco (dados diferentes, regras ou índices "não publicados" logo após o deploy)

- **Causa:** o `.env` escolhe o projeto (`VITE_USE_FALLBACK_DB`), mas o deploy vai para o `default` quando não há `--project`.
- **Como identificar:** a mensagem de índice ausente no Histórico de Ações mostra o **projeto consultado**. Compare com o `.env`.
- **Correção:** publique no mesmo projeto, por exemplo `--project fallback`. Ver [Build e Deploy](Build-e-Deploy#escolha-do-projeto).

## Deploy

### `HTTP Error: 403, Caller does not have required permission to use project ...`

- **Causa:** a conta logada no Firebase CLI não tem acesso a esse projeto.
- **Como identificar:** `npx firebase-tools login:list` mostra a conta ativa.
- **Correção:** entre com a conta certa (`npx firebase-tools login:add`) e ative-a com `npx firebase-tools login:use seu-email@exemplo.com`, ou use `--account seu-email@exemplo.com` no comando.

### PowerShell: "The '<' operator is reserved for future use"

- **Causa:** o comando foi digitado com `--account <email>`, com os sinais `< >`.
- **Correção:** escreva o e-mail sem os sinais: `--account seu-email@exemplo.com`.

### Deploy das Functions falha pedindo o plano Blaze

- **Causa:** Cloud Functions exigem o plano pago do Firebase.
- **Correção:** faça o upgrade do projeto ou publique sem `functions`. Só a geração de nova senha temporária fica indisponível: a tela mostra *"Serviço de redefinição de senha indisponível"*.

## Histórico de Ações

### "Os índices do histórico não estão publicados no projeto X"

- **Causa:** o índice composto exigido pelo filtro não existe nesse projeto.
- **Correção:** `npx firebase-tools deploy --only firestore:indexes --project <alias do projeto X>`. Detalhes em [Logs e Auditoria](Logs-e-Auditoria#índices-do-firestore).

### "Os índices do histórico ainda estão sendo construídos"

- **Causa:** os índices foram publicados há pouco.
- **Correção:** aguarde alguns minutos. O andamento aparece no Firebase Console → Firestore → Índices.

### "Total indisponível"

- **Causa:** a contagem no servidor falhou. Em geral é o mesmo motivo dos índices, ou uma falta de permissão.
- **Correção:** a mesma dos itens anteriores.

## Acesso e permissões

### "Operação recusada pelas regras de segurança do servidor" (`permission-denied`)

- **Causas possíveis:**
  - as regras novas não foram publicadas no projeto em uso;
  - a conta não é operacional (bloqueada, pendente ou com troca de senha pendente);
  - o cargo não permite a ação.
- **Como identificar:** confira o documento `users/{uid}` no Console (`perfil`, `ativo`, `statusAprovacao`, `trocaSenhaObrigatoria`).
- **Correção:** publique as regras ou ajuste a conta pela Administração. Ver [Usuários, Cargos e Permissões](Usuários-Cargos-e-Permissões).

### A tela fica em "Cadastro em análise"

- **Causa:** a conta é um Convidado aguardando aprovação.
- **Correção:** uma conta da Administração aprova em **Administração → Cadastros pendentes**. Se ainda não existe nenhum administrador, siga [Primeira conta de Administração](Usuários-Cargos-e-Permissões#primeira-conta-de-administração).

### Login recusado com "desativado pela Administradora" ou "cadastro foi recusado"

- **Causa:** a conta está bloqueada ou o cadastro foi rejeitado.
- **Correção:** a Administração desbloqueia a conta na aba **Usuários**. Um cadastro rejeitado só é reavaliado se a Administração excluir o perfil: no próximo login, a pessoa volta como Convidado pendente.

### Não aparece "Esqueci minha senha" no login

- O sistema **não tem** recuperação de senha por e-mail.
- A Administração gera uma **nova senha temporária** pelo botão 🔑 em **Administração → Usuários**. Isso exige as Cloud Functions publicadas.

## Emuladores e testes

### "Could not start Firestore Emulator, port taken"

- **Causa:** a porta 8181 está ocupada. A porta padrão, 8080, costuma estar em uso por outros programas, por isso o projeto usa 8181. Outra causa é um processo Java órfão de uma execução anterior.
- **Como identificar:**
  - Windows: `netstat -ano | findstr :8181`;
  - Linux/macOS: `lsof -i :8181`.
- **Correção:** os scripts `npm run test:rules`, `test:funcoes` e `emuladores` já encerram o Java que eles mesmos iniciaram. Se o processo for de outra origem, feche-o ou troque a porta em `firebase.json` e em `src/data/datasources/firebase.ts`.

### "Could not spawn `java -version`" ou emulador do Firestore não inicia

- **Causa:** Java não instalado.
- **Correção:** instale um JDK 11 ou superior e verifique com `java -version`.

### Functions no emulador: "User code failed to load. Cannot determine backend specification. Timeout after 10000"

- **Causa:** a descoberta das funções demora mais que 10 s enquanto os outros emuladores sobem, principalmente em pastas sincronizadas como OneDrive.
- **Correção:** use `npm run emuladores` ou `npm run test:funcoes`, que definem `FUNCTIONS_DISCOVERY_TIMEOUT=60`. Rodando o `firebase` diretamente, defina essa variável antes.

### Testes de regras falham com `ECONNREFUSED 127.0.0.1:8181`

- **Causa:** o Jest foi executado sem os emuladores, por exemplo `npx jest src/tests/rules`.
- **Correção:** use `npm run test:rules` ou `npm run test:funcoes`, que sobem os emuladores antes.

### `npm run lint` termina com erros

- **Causa:** erros antigos em arquivos fora do app:
  - `coverage/lcov-report/`, relatório gerado;
  - `scripts/criarFormularioBugReTool.js`, script do Google Apps Script com os globais `FormApp` e `Logger`;
  - `scripts/criarIssuesGitHub.js`, que usa `process`.
- **Observação:** a configuração do ESLint cobre apenas `.js`/`.jsx`, então os arquivos `.ts`/`.tsx` do app não são analisados. Esses erros não afetam o build.

### Avisos no `npm run build`

"Some chunks are larger than 500 kB" e `INEFFECTIVE_DYNAMIC_IMPORT` são avisos conhecidos e não impedem o build.

## FAQ

**Posso escolher meu cargo ao me cadastrar?**
Não. Toda conta nova entra como Convidado, e o cargo é definido pela Administração na aprovação. Depois, dá para pedir outro cargo pelo menu do perfil.

**Como descubro quem alterou um registro?**
Em **Administração → Histórico de ações**, filtrando por recurso, usuário ou período. Clique na linha para ver os valores anteriores.

**Excluir um usuário apaga a conta dele no Firebase?**
Apaga só o perfil. A conta de autenticação só pode ser removida no Firebase Console.

**Os dados dos emuladores ficam salvos?**
Não. Eles se perdem quando os emuladores param. Rode `node scripts/semearEmulador.mjs` de novo para recriar as contas de demonstração.
