
# Heurísticas de Nielsen — Bella's Festas

Análise das **Heurísticas de Nielsen** aplicadas às telas do protótipo **Bella's Festas** 

---

## Heurísticas Aplicadas

* **Heurística 1 – Visibilidade do status do sistema:**
  * **Onde:** Telas de Onboarding, Cadastro de Fornecedor, Resumo do Evento, Orçamento, Conversas, Chat (`Kelly Confeitaria`) e Checklist.
  * **Como se manifesta:** O sistema informa continuamente ao usuário o estado atual do fluxo e dos dados por meio dos 4 pontos de progresso no onboarding, contador de caracteres (`0/200`) na descrição do fornecedor, gráfico circular de conclusão (`75% Concluído`), barra de comprometimento financeiro (`84%`), indicador de presença online (`• Online`) e disponibilidade confirmada (`✓ Disponibilidade confirmada`) nos fornecedores, além da contagem de itens pendentes (`7 pendentes`) no checklist.

* **Heurística 2 – Correspondência entre o sistema e o mundo real:**
  * **Onde:** Telas de Cadastro (Cliente/Fornecedor), Início, Dados do Evento, Chat e Checklist.
  * **Como se manifesta:** Emprega linguagem natural e contextualizada ao planejamento de festas e à realidade local (*"Planeje sua festa em Itacoatiara em um só lugar"*, *"Vamos celebrar?"*), diálogos cotidianos no chat de negociação, agrupamento cronológico no checklist (*1 Semana Antes*, *1 Dia Antes*, *No Dia da Festa*) e formatos familiares de telefone `(92) 99999-9999`, e-mail, data, horário e moeda (`R$`).

* **Heurística 3 – Controle e liberdade do usuário:**
  * **Onde:** Telas de Onboarding, Login/Cadastro, Acessibilidade, Edição de Evento e Chat de Orçamento.
  * **Como se manifesta:** Permite avançar, voltar ou cancelar fluxos com botões como *"Pular"*, *"Anterior"*, *"Próximo"*, *"Cancelar"* e retorno (`←`) no cabeçalho, além de opções para exibir/ocultar senha, restaurar configurações padrão e decidir diretamente no chat entre *"Negociar"* ou *"Aceitar"* uma proposta de orçamento.

* **Heurística 4 – Consistência e padrões:**
  * **Onde:** Todas as telas dos fluxos de Cliente e Fornecedor.
  * **Como se manifesta:** Mantém a mesma paleta em tons de roxo, fundos claros, cartões arredondados, cabeçalho com título e botão de voltar (`←`), hierarquia de botões e barra de navegação inferior fixa nas telas principais.

* **Heurística 5 – Prevenção de erros:**
  * **Onde:** Telas de Cadastro de Fornecedor, Exclusão de Evento e Fluxo de Orçamento.
  * **Como se manifesta:** Informa requisitos prévios nos campos (como tamanho de senha e formato/limite de imagem), apresenta o status de disponibilidade e contratação dos fornecedores (*Contratado*, *Em Cotação*) antes de novas escolhas e exibe um modal de confirmação com alerta antes de excluir permanentemente um evento.

* **Heurística 6 – Reconhecimento em vez de memorização:**
  * **Onde:** Telas Início, Criar Evento, Gerenciar Evento, Meus Fornecedores e Decoração.
  * **Como se manifesta:** Em vez de exigir que o usuário lembre ou digite tudo do zero, exibe categorias, tipos de evento, fornecedores, prazos e referências visuais de decoração (*Arco de Balões*, *Mesa do Bolo*, *Luzes Varal*, *Arranjos*) com ícones e rótulos claros, destacando a seleção ativa.

* **Heurística 7 – Flexibilidade e eficiência de uso:**
  * **Onde:** Telas Início, Convidados, Tarefas, Meus Fornecedores, Conversas e Checklist.
  * **Como se manifesta:** Oferece busca por nome, filtros rápidos em abas (*Todos, Confirmados, Pendentes, Recusados*; *Pendentes, Concluídas*), ação de *"Comparar Orçamentos"* e botões de ação direta (`+ Criar Evento`, `+ Adicionar Convidado`, `+ Registrar Despesa`, `+ Nova Tarefa`, `Nova Conversa`, `+ Buscar Fornecedor`, `+ Adicionar Item`, `+ Adicionar Referências`).

* **Heurística 8 – Estética e design minimalista:**
  * **Onde:** Todas as telas (especialmente Onboarding, Cards de Fornecedores, Conversas e Resumo do Evento).
  * **Como se manifesta:** Organiza o conteúdo em cartões limpos com espaçamento consistente e exibe apenas as informações essenciais de cada etapa (valor cotado, status, prazo, resumo financeiro ou próximos passos), evitando poluição visual.
