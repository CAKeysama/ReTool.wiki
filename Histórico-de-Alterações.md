# Histórico de Alterações

Marcos relevantes, com base no histórico do Git. Datas no formato dia/mês/ano de 2026.

| Data | Marco |
| --- | --- |
| 09/04 – 17/04 | Repositório criado. Refatoração para o layout com barra lateral, "Peças" renomeadas para **Dispositivos**, paginação e *toasts* |
| 05/05 – 20/05 | Projeto React + Firebase Hosting, atalhos globais de teclado, página **Sobre**, logos da Baldan e da Fatec Matão, interface mobile com navegação inferior |
| 22/05 | Botão flutuante de reporte de bugs |
| 27/05 | Script de criação de issues e *labels* no GitHub |
| 08/06 | Busca multidimensional, formulário de dispositivos padronizado e **importação em massa** por CSV/XLSX |
| 12/06 | **Clean Architecture** (domínio, dados, aplicação e apresentação), testes com Jest, bloqueio de classificações duplicadas na importação, remoção do utilitário de limpar o banco |
| 13/06 – 17/06 | Formulário de dispositivo com criação de classificações no próprio formulário, modal de importação, configuração de projeto principal e de *fallback* |
| 28/07 – 30/07 | **Ações em massa** com progresso; atalhos `D`/`E` nas listas |
| 24/08 | "Utilizações" renomeadas para **Reutilizações** |
| 04/09 | **Upload de imagens e PDFs** no Cloud Storage |
| 15/09 – 17/09 | **Controle de acesso (RBAC)** no servidor com regras do Firestore/Storage, matriz oficial de cargos, remoção do superusuário fixo, exclusão de usuários e **notificações** |
| 20/09 | **Máquina de estados** da reutilização com filas por perfil, abas Fila do Projetista, Fila da Engenharia e Histórico Geral, e **auditoria completa** das mutações |
| 22/09 – 23/09 | Remoção do estado "Em andamento - OS", nova tabela de histórico de reutilizações, **propagação automática de imagens** por número da peça e ajustes visuais |
| 29/09 | **Administração**: cadastro público como Convidado com aprovação, solicitações de alteração de cargo, conta com senha temporária e troca obrigatória, tela de Histórico de Ações com paginação e filtros; Cloud Function de nova senha temporária; remoção de um administrador fixo; correção dos índices e das consultas do histórico. Branch `feat/administracao-acessos-auditoria` |
| 04/10 – 06/10 | Importação pela chave **Código + Dispositivo**, verificação e limpeza de **duplicados**, listas paginadas, catálogo de busca e Reutilizações consultadas no servidor |
| 11/10 | **"Esqueci minha senha"** por e-mail no lugar da Cloud Function (projeto no plano gratuito) e **CI no GitHub Actions** (qualidade, regras e E2E com Playwright) |
| 20/10 | **Versão visível** em todas as telas (2.7.1). Filtros de Família e Produto. Regras do Storage corrigidas, exclusão que preserva imagens em uso e propagação em transações (2.8.0) |
| 27/10 | Solicitação da Engenharia **direto ao 1º filtro** (2.9.0). **Imagem do dispositivo compartilhada pelo Nº dispositivo** e imagem da peça um a um; **Hard Saving** definido por Projetista e Administração (2.10.0). Revisão de textos e consistência no padrão Apple; CI detecta o banco fallback (2.10.1) |
| 08/11 | Filtros de **Código da peça** e **Descrição da peça** na lista de dispositivos; Hard Saving exigido zero na solicitação da Engenharia (garantido também pelas regras); contagem da Home com o critério da linha de imagens (2.11.0) |

Detalhes de cada mudança: `git log` no repositório.
