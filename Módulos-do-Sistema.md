# Módulos do Sistema

Telas e regras de negócio da área industrial. As permissões citadas vêm da matriz em [Usuários, Cargos e Permissões](Usuários-Cargos-e-Permissões). Todas as operações de escrita geram registro em [Logs e Auditoria](Logs-e-Auditoria).

Os nomes entre aspas e em negrito são os textos exatos da interface.

## Home (`/`)

- Busca rápida com sugestões enquanto se digita. `Enter` abre o dispositivo selecionado ou a lista filtrada (`/dispositivos?q=...`).
- **"Novo dispositivo"**, para quem pode cadastrar.
- Cartões com o total de Nº dispositivo únicos (`D`, mesmo critério da linha de imagens: caixa, espaços e caracteres invisíveis não diferenciam; inclui desativados), de reutilizações (`U`) e, para quem cadastra ou edita, de categorias (`C`).
- Botão flutuante de reporte de bugs, que abre o formulário no Google Forms. Ver [Guia do Desenvolvedor → Scripts](Guia-do-Desenvolvedor#scripts-auxiliares).
- **"Sobre o projeto"** abre a tela **Sobre** (`/sobre`): objetivo, equipe, orientador, instituição e empresa parceira.

## Dispositivos (`/dispositivos`)

### Lista

- **Busca** por nome, código, descrição, família, produto, categoria e palavras-chave. Ignora acentos e maiúsculas e trata vírgula como ponto.
- Todos os filtros se combinam (E) e ficam na URL. Com texto, Família, Produto, Código ou Descrição, a busca roda no catálogo compacto, sem índice novo no Firestore.
- **Filtros:**
  - **Categoria**, pelo campo `categoriaId`;
  - **Família** e **Produto**;
  - **Código da peça** e **Descrição da peça**: trecho só naquele campo (sem acento e sem caixa; na descrição, espaços repetidos contam como um). Desde a 2.11.0;
  - **Processo industrial** (Shotblaster, Coping, Sawing, Drilling). Não é um campo próprio: busca o termo em nome, descrição e palavras-chave.
- **Paginação:** 10, 25, 50 ou 100 itens por página.
- **"Importar"** planilha: quem pode cadastrar.
- **"Ações em massa"**: quem pode excluir. Exclui ou desativa vários dispositivos, com barra de progresso.
- **"Duplicados"**: Administração. Remove registros repetidos da mesma combinação Código + Nº dispositivo.

### Cadastro e edição

Formulário em modal (`DispositivoForm`), aberto por **"Novo dispositivo"** (ou pela ação de editar). Restrito a quem pode cadastrar e editar (Administração e Projetista).

| Campo na tela | Campo no Firestore | Observação |
| --- | --- | --- |
| Nº dispositivo | `nome` | Também é a chave da [propagação da imagem do dispositivo](#propagação-automática-da-imagem-do-dispositivo) |
| Código da peça | `codigo` | |
| Família do produto | `familiaId` | Pode ser criada no próprio formulário |
| Produto | `produtoId` | Idem |
| Categoria | `categoriaId` | Idem |
| Peso (g) | `peso` | Texto, em gramas |
| Palavras-chave | `palavrasChave` | Lista; `Enter` ou vírgula adicionam |
| Descrição da peça | `descricao` | |
| Imagem da peça | `imagemPeca` | URL do arquivo no Storage; colocada um a um |
| Imagem do dispositivo | `imagemDispositivo` | URL do arquivo no Storage; compartilhada pelo mesmo Nº dispositivo |
| Documentos técnicos (PDF) | `anexos` | Metadados dos arquivos no Storage |

A edição grava **só os campos alterados**, para não apagar o que outra pessoa mudou enquanto o formulário estava aberto.

**Arquivos:** imagens JPG, PNG ou WEBP até 10 MB; PDFs até 25 MB. Os arquivos vão para `retool/dispositivos/{dispositivoId}/{categoria}/` no Storage (detalhes em [Firebase e Firestore](Firebase-e-Firestore#cloud-storage)).

### Propagação automática da imagem do dispositivo

A **imagem do dispositivo** enviada para um dispositivo aparece em todos os dispositivos com o **mesmo Nº dispositivo**, mesmo que o código da peça seja outro. Exemplo: uma foto enviada no MAT04670 aparece em todos os MAT04670.

A **imagem da peça não é propagada**: ela é colocada um a um.

- **Mesmo Nº:** a comparação ignora maiúsculas, espaços nas pontas, espaços repetidos e caracteres invisíveis de planilha. "MAT04670" e " mat04670 " são o mesmo Nº; "MAT 04670" é outro, porque o espaço interno conta.
- **Quem recebe:** os dispositivos do mesmo Nº com a imagem do dispositivo **vazia**, ou que ainda usam a imagem anterior da origem (quem seguia a imagem da linha acompanha a troca).
- **Quem não recebe:** dispositivos com uma imagem própria, diferente, e dispositivos de outro Nº.
- **Na criação**, um dispositivo novo sem imagem do dispositivo **herda** a imagem que já exista no mesmo Nº. A importação faz o mesmo.
- **Limpar** a imagem de um dispositivo não dispara nada.
- **Dispositivos que já existiam** sem imagem só recebem a imagem quando alguém enviar ou trocar a imagem do dispositivo de um deles. Não há preenchimento retroativo.
- A gravação é feita em transações de até 100 dispositivos, que conferem cada um na hora de gravar: uma imagem gravada por outra pessoa no meio tempo nunca é sobrescrita.
- Cada dispositivo alterado recebe um registro de auditoria, e um aviso informa quantos receberam a imagem.
- **Implementação:** a regra pura fica em `calcularPropagacaoImagens()` (`src/domain/entities/dispositivo.ts`, com testes); a leitura e a gravação da linha, em `src/data/repositories/FirestoreImagensLinha.ts`; a orquestração, em `propagarImagensPorNumero()` (`src/context/ReToolContext.tsx`).

### Detalhes (`/dispositivos/:id`)

- **"Dados do dispositivo"**: campos do cadastro, imagens e PDFs (**"Anexos"**). Campo vazio aparece como "—".
- **"Resumo"**: número de reutilizações, *Hard Saving* total, primeira e última reutilização e data de cadastro.
- **"Reutilizações"**: histórico do dispositivo, em tabela com linha expansível.
- Ações por cargo:
  - **"Editar"** — Administração e Projetista;
  - **"Nova reutilização"** (registro direto) — Administração e Projetista;
  - **"Solicitar reutilização"** — Engenharia. Fica no mesmo lugar de "Nova reutilização";
  - excluir reutilização — Administração.

### Exclusão

Somente a Administração exclui dispositivos. A exclusão apaga do Storage os arquivos do dispositivo, **exceto as imagens que outros dispositivos ainda usam** (a propagação grava o mesmo link em vários dispositivos). Se a checagem falhar, o arquivo é mantido. "Desativar" apenas marca `ativo: false`.

## Classificações (`/categorias`)

Tela **Classificações** (item **"Classificações"** do menu, atalho `C`), acessível à Administração e ao Projetista. Mantém três cadastros usados nos dispositivos:

| Cadastro | Coleção | Exemplo |
| --- | --- | --- |
| Categorias | `categorias` | Ferramentas de corte, EPIs, gabaritos |
| Famílias de produto | `familias` | Grupo de manufatura |
| Produtos | `produtos` | Nome comercial ou modelo |

- Criar, editar e reativar um item inativo: Administração e Projetista.
- Excluir ou desativar, individualmente ou em massa: Administração.
- A coleção `tipos` também existe no código (contexto, repositório e regras), mas **nenhuma tela a utiliza hoje**.

## Importação em lote

Aberta por **"Importar"** na lista de dispositivos. Aceita `.csv` ou `.xlsx`; há uma planilha de exemplo em `retool/docs/RETOOL import test.xlsx`.

Colunas reconhecidas (qualquer um dos nomes):

| Dado | Colunas aceitas |
| --- | --- |
| Nº dispositivo | `Dispositivo`, `Nº Dispositivo`, `N Dispositivo`, `Nome` |
| Código | `Código`, `Codigo`, `Código da Peça`, `Codigo da Peca` |
| Descrição | `Descrição`, `Descricao`, `Descrição da Peça`, `Descricao da Peca` |
| Categoria | `Categoria`, `CATEGORIA`, `Tipo de Dispositivo`, `Tipo Dispositivo`, `Tipo` |
| Família | `Familia`, `Familia_do_Produto`, `Familia do Produto` |
| Produto | `Produto`, `PRODUTO` |
| Peso | `Peso`, `Peso (Kg)`, `Peso Dispositivo (Kg)` |
| Palavras-chave | `Palavra chave`, `Palavras chaves`, `Palavras-chave`, `Palavras chave` |

Regras:

- A identidade de um dispositivo é a combinação **Código + Nº dispositivo**, comparada sem diferenciar maiúsculas, espaços e caracteres invisíveis. A mesma combinação **atualiza** o registro existente; uma combinação nova **cria** outro. Registros que já estão iguais não são regravados.
- Categorias, famílias e produtos inexistentes são criados sem duplicar nomes. A comparação ignora maiúsculas e espaços nas pontas.
- Dispositivos **novos** sem imagem do dispositivo herdam a imagem do mesmo Nº dispositivo, como no cadastro manual.
- A importação gera um registro de auditoria do tipo *Importação* com os totais.
- Detalhes técnicos: `retool/docs/IMPORTACAO_DISPOSITIVOS.md`.

## Reutilizações (`/reutilizacoes`)

Fluxo de reutilização de dispositivos entre a **Engenharia** (quem solicita) e o **Projetista – Ferramentaria** (quem analisa). A máquina de estados fica em `src/domain/entities/reutilizacao.ts` e é repetida nas regras do Firestore.

```mermaid
stateDiagram-v2
  [*] --> EmAnaliseProjetista: Engenharia envia a solicitação (1º filtro)
  EmAnaliseProjetista --> Aprovada: Projetista aprova
  EmAnaliseProjetista --> NaoAprovada: Projetista não aprova (motivo)
  NaoAprovada --> AguardandoNovoFiltro: Engenharia solicita dispositivo novo
  AguardandoNovoFiltro --> EmAnaliseProjetista: Projetista encontra similar (2º filtro)
  AguardandoNovoFiltro --> LiberadoFabricacao: Projetista libera fabricação
  Aprovada --> [*]
  LiberadoFabricacao --> [*]
  EmAnaliseProjetista: Em análise (Projetista)
  Aprovada: Reutilização aprovada
  NaoAprovada: Reutilização não aprovada
  AguardandoNovoFiltro: Aguardando novo filtro (Projetista)
  LiberadoFabricacao: Liberado para fabricação (novo dispositivo)
```

A solicitação da Engenharia **vai direto para a Fila do Projetista** ao ser enviada, e o Projetista e a Administração são notificados na hora. Não existe mais o passo de envio separado.

| Transição | Quem executa |
| --- | --- |
| Criação → Em análise (Projetista) | Engenharia |
| Em análise (Projetista) → Aprovada / Não aprovada | Projetista, Administração |
| Não aprovada → Aguardando novo filtro | Engenharia, Administração |
| Aguardando novo filtro → Em análise (Projetista) / Liberado para fabricação | Projetista, Administração |
| Em análise (Engenharia) → Em análise (Projetista) | Engenharia, Administração. Só para rascunhos antigos, criados antes da versão 2.9.0 (botão **"Solicitar análise"**) |

### Hard Saving

- A Engenharia **não informa** o Hard Saving: a solicitação nasce com 0.
- Projetista e Administração definem o valor pelo botão **"Hard Saving"** nos cartões da Fila do Projetista ou por **"Editar Hard Saving"** na linha expandida do Histórico geral.
- O campo aceita o formato brasileiro ("1.500,50", "1500,50", "1.500" = mil e quinhentos) e o ponto decimal ("1500.50"). Valores negativos ou inválidos são recusados.
- As regras do Firestore deixam o Projetista alterar **só** o `hardSaving` (número ≥ 0) fora das transições do fluxo. Cada alteração é auditada com o valor anterior e o novo ("Definiu Hard Saving").
- Na criação pela Engenharia, as regras exigem `hardSaving` zero ou ausente (2.11.0).
- A Engenharia de Processo (o "Processista") **vê** o Hard Saving na página do dispositivo e nas Reutilizações, mas não o informa ao solicitar: as regras do Firestore só aceitam 0 (ou o campo ausente) na criação pela Engenharia.

### Abas

- **Fila do Projetista** (Projetista e Administração): em análise pelo Projetista e aguardando novo filtro.
- **Fila da Engenharia** (Engenharia e Administração): retornos aprovados ou não aprovados e eventuais rascunhos antigos.
- **Histórico geral** (todos os cargos): tabela com filtros por texto, status e dispositivo, linhas expansíveis e ações em massa para a Administração.

Outras regras:

- Administração e Projetista também registram reutilizações diretamente, já como histórico, pela tela do dispositivo.
- Registros antigos com status `pendente`, `aprovado`, `rejeitado` ou `Em andamento - OS` são convertidos na leitura para os estados atuais.
- Cada transição notifica a fila seguinte ou o solicitante (ver [Notificações](Notificações)) e é auditada.
- **"Como funciona o fluxo"** abre um modal com etapas, estados e permissões.

## Atalhos de teclado

Globais (`src/hooks/useHotkeys.tsx`), ignorados enquanto se digita em um campo. A lista também fica em **"Atalhos de teclado"**, recolhida no rodapé da barra lateral.

| Tecla | Ação |
| --- | --- |
| `H` | Home |
| `D` | Dispositivos |
| `U` | Reutilizações |
| `C` | Classificações (quem cadastra ou edita) |
| `A` | Administração (somente Administração) |
| `/` | Foco na busca da Home |
| `Esc` | Fecha o modal aberto (tratado pelos próprios modais) |

> **Limitação conhecida:** o `useHotkeys` tem um caso para a tecla `N` (novo registro), mas nenhuma tela registra essa ação, então ela **não faz nada**. Desde a versão 2.10.1 a interface não a anuncia mais. O cadastro é aberto por **"Novo dispositivo"**.

Nas listas navegáveis (`FocusableList`): setas e `Home`/`End` movem o foco, `Enter` abre o item, `E` edita e `D` exclui, quando o cargo permite.
