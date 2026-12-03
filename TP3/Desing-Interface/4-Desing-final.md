<div align="center">
  <h1>📱 Design Final — Bella's Festas</h1>
  <p>
    Documentação visual e funcional das <strong>28 interfaces finais</strong> desenvolvidas no Figma para o aplicativo <strong>Bella's Festas</strong> (Itacoatiara – AM), contemplando a jornada completa de <strong>Clientes</strong> e <strong>Fornecedores</strong>.
  </p>
</div>

<hr>

<h2>📋 Visão Geral do Design Final</h2>
<p>
  Nesta etapa de alta fidelidade, consolidamos a identidade visual do projeto (paleta centrada em <code>#941BA6</code> e <code>#F6F2E5</code>), tipografia legível, ícones acompanhados de rótulos textuais e componentes padronizados com cantos arredondados. A arquitetura da interface foi dividida em <strong>6 módulos sequenciais</strong> (Tutorial + 5 Blocos Funcionais) para organizar os fluxos de navegação e facilitar a avaliação heurística e de acessibilidade.
</p>

<ul>
  <li>00. Tutorial (Onboarding)</strong></a> — 8 telas de boas-vindas e instrução inicial (4 para Clientes e 4 para Fornecedores).</li>
  <li>01. Bloco 1 — Acesso e Navegação</strong></a> — 4 telas de autenticação, vitrine inicial e acessibilidade.</li>
  <li>02. Bloco 2 — Criação e Gestão de Eventos</strong></a> — 5 telas cobrindo o ciclo de vida do evento.</li>
  <li>03. Bloco 3 — Painel de Gestão</strong></a> — 2 telas de comando central e resumo consolidado da festa.</li>
  <li>04. Bloco 4 — Módulos Operacionais</strong></a> — 7 telas de organização detalhada e negociação.</li>
  <li>05. Bloco 5 — Fluxo de Fornecedores</strong></a> — 4 telas dedicadas aos prestadores de serviço locais.</li>
</ul>

<hr>

<!-- BLOCO 0: TUTORIAL -->
<h2 id="bloco-0-tutorial">00. Tutorial (Onboarding)</h2>
<p>
  <strong>O que foi desenvolvido:</strong> Fluxo de primeiro acesso dividido em dois perfis distintos. Apresenta a proposta de valor da plataforma em 4 passos objetivos com indicadores de progresso, navegação bidirecional (<em>Anterior</em> / <em>Próximo</em>) e opção <em>Pular</em> visível para dar liberdade de navegação ao usuário.
</p>

<h3>👤 Onboarding — Perfil Cliente (Telas 01 a 04)</h3>
<table>
  <tr>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tutorial 1" src="https://github.com/user-attachments/assets/06701514-6227-4f9e-b7b9-e08a22ef75a3" /><br>
      <strong>01. Boas-vindas</strong><br>
      <sub>Planejamento centralizado em Itacoatiara</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tutorial 2" src="https://github.com/user-attachments/assets/6352cb6d-8c2c-482f-bc42-11b34c192479" /><br>
      <strong>02. Encontre Fornecedores</strong><br>
      <sub>Busca, comparação e agendas locais</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tutorial 3" src="https://github.com/user-attachments/assets/6389a97f-0746-487e-bd38-5e7f5babbca9" /><br>
      <strong>03. Organize cada detalhe</strong><br>
      <sub>Gestão de convidados, tarefas e gastos</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tutorial 4" src="https://github.com/user-attachments/assets/05f2f694-216c-4bfc-b1ba-93294b37c98b" /><br>
      <strong>04. Converse e Contrate</strong><br>
      <sub>Negociação direta e fechamento seguro</sub>
    </td>
  </tr>
</table>

<h3>🏪 Onboarding — Perfil Fornecedor (Telas 05 a 08)</h3>
<table>
  <tr>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tutorial 5" src="https://github.com/user-attachments/assets/1b154fd8-0c07-4529-b718-778d99f2d8ea" /><br>
      <strong>05. Divulgue seu Trabalho</strong><br>
      <sub>Visibilidade para clientes da cidade</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tutorial 6" src="https://github.com/user-attachments/assets/58ad0ada-cf3a-437e-bf72-9e6253509d13" /><br>
      <strong>06. Monte Sua Vitrine</strong><br>
      <sub>Exibição de portfólio, pacotes e valores</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tutorial 7" src="https://github.com/user-attachments/assets/b49aede6-5788-41f3-a206-38e5b669d981" /><br>
      <strong>07. Controle sua Agenda</strong><br>
      <sub>Gestão de datas e prevenção de conflitos</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tutorial 8" src="https://github.com/user-attachments/assets/0d6eafc5-65fc-4539-911e-26119797d5a4" /><br>
      <strong>08. Receba Ofertas</strong><br>
      <sub>Atendimento ágil e fechamento no app</sub>
    </td>
  </tr>
</table>

<hr>

<!-- BLOCO 1 -->
<h2 id="bloco-1-acesso">01. Bloco 1 — Acesso e Navegação</h2>
<p>
  <strong>O que foi desenvolvido:</strong> Portas de entrada e navegação principal do aplicativo. Inclui cadastro com seletor de perfil (<em>Sou Cliente</em> / <em>Sou Fornecedor</em>), login com atalho direto para recursos inclusivos, página inicial filtrada por localização (<em>Itacoatiara – AM</em>) com categorias de serviços e destaques disponíveis, além de uma tela dedicada de configurações de acessibilidade[cite: 1, 2, 3, 4].
</p>
<table>
  <tr>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Cadastro de cliente" src="https://github.com/user-attachments/assets/c0bb5f76-7b9b-48b0-9af6-ec4efba2997f" /><br>
      <strong>Cadastro de Cliente</strong><br>
      <sub>Formulário enxuto com seletor de perfil</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Login" src="https://github.com/user-attachments/assets/d5d5acd9-7faf-42f7-84bc-d626d8f0600f" /><br>
      <strong>Login (Entrar)</strong><br>
      <sub>Autenticação e botão de acessibilidade</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Início do cliente" src="https://github.com/user-attachments/assets/c4c01865-1368-453c-a049-c1a7e03298f0" /><br>
      <strong>Início do Cliente</strong><br>
      <sub>Busca, categorias e vitrine em destaque</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Acessibilidade" src="https://github.com/user-attachments/assets/de566f1a-be25-4be7-ad5a-3c48f7c339ba" /><br>
      <strong>Acessibilidade</strong><br>
      <sub>Fonte (A-/A+), alto contraste, leitor e animações</sub>
    </td>
  </tr>
</table>

<hr>

<!-- BLOCO 2 -->
<h2 id="bloco-2-criacao">02. Bloco 2 — Criação e Gestão de Eventos</h2>
<p>
  <strong>O que foi desenvolvido:</strong> Fluxo completo de criação e manutenção de festas. Permite acompanhar eventos próximos e encerrados com barras de progresso, escolher a categoria da celebração (Aniversário, Casamento, Formatura, etc.), definir data, horário, local, público e orçamento inicial, editar parâmetros e confirmar a exclusão através de modal preventivo.
</p>
<table>
  <tr>
    <td align="center" width="33%">
      <img width="360" alt="Bella&#39;s Festas · Meus Eventos" src="https://github.com/user-attachments/assets/a1f4747b-4925-4e85-b734-e61b27d9982b" /><br>
      <strong>Meus Eventos</strong><br>
      <sub>Cards com contagem regressiva e % concluído</sub>
    </td>
    <td align="center" width="33%">
      <img width="360" alt="Bella&#39;s Festas · Criar Evento · Categoria" src="https://github.com/user-attachments/assets/82820dab-7ab5-4dd9-b456-373bf1269937" /><br>
      <strong>Criar Evento (Categoria)</strong><br>
      <sub>Seleção visual do tipo de celebração</sub>
    </td>
    <td align="center" width="33%">
      <img width="360" alt="Bella&#39;s Festas · Dados do Evento" src="https://github.com/user-attachments/assets/0d242db3-a014-4591-bd0c-355a5a44524e" /><br>
      <strong>Dados do Evento</strong><br>
      <sub>Data, horário, bairro, convidados e orçamento</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img width="360" alt="Bella&#39;s Festas · Editar Evento" src="https://github.com/user-attachments/assets/2f4f8448-4d46-4709-b6b2-8c93c3415198" /><br>
      <strong>Editar Evento</strong><br>
      <sub>Alteração de detalhes e ação de exclusão</sub>
    </td>
    <td align="center" width="33%">
      <img width="360" alt="Bella&#39;s Festas · Confirmar exclusão" src="https://github.com/user-attachments/assets/dd6fd41f-4e26-44f5-96fb-ccfcaac6e68d" /><br>
      <strong>Confirmar Exclusão</strong><br>
      <sub>Diálogo de segurança contra perda de dados</sub>
    </td>
    <td align="center" width="33%"></td>
  </tr>
</table>

<hr>

<!-- BLOCO 3 -->
<h2 id="bloco-3-painel">03. Bloco 3 — Painel de Gestão</h2>
<p>
  <strong>O que foi desenvolvido:</strong> Central de comando do evento selecionado. Apresenta uma grade de acesso rápido aos 6 módulos operacionais da festa e uma tela de resumo executivo com percentual geral de conclusão, saldo financeiro, confirmações de presença, alertas de pendências e botão para exportação do resumo.
</p>
<table>
  <tr>
    <td align="center" width="50%">
      <img width="360" alt="Bella&#39;s Festas · Gerenciar Evento" src="https://github.com/user-attachments/assets/9d0939fd-c95c-40a6-854e-361df7af18e3" /><br>
      <strong>Gerenciar Evento</strong><br>
      <sub>Hub de navegação para os 6 módulos da festa</sub>
    </td>
    <td align="center" width="50%">
      <img width="360" alt="Bella&#39;s Festas · Resumo do Evento" src="https://github.com/user-attachments/assets/ddb06d00-97e8-4ebc-84b3-bcf3c42f18e1" /><br>
      <strong>Resumo do Evento</strong><br>
      <sub>Indicadores consolidados, pendências e exportação</sub>
    </td>
  </tr>
</table>

<hr>

<!-- BLOCO 4 -->
<h2 id="bloco-4-modulos">04. Bloco 4 — Módulos Operacionais</h2>
<p>
  <strong>O que foi desenvolvido:</strong> Conjunto de ferramentas práticas para o planejamento dia a dia: controle de convidados com filtros de RSVP, acompanhamento financeiro por categoria com barra de comprometimento, lista de tarefas priorizadas, gestão de fornecedores contratados/em cotação, chat integrado com card interativo de orçamento, mural de inspiração de decoração e checklist cronológico.
</p>
<table>
  <tr>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Convidados" src="https://github.com/user-attachments/assets/80affe0f-3191-4a15-b547-86e189e2ffb2" /><br>
      <strong>Convidados</strong><br>
      <sub>Busca, filtros de status e acompanhantes</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Orçamento" src="https://github.com/user-attachments/assets/b0e3a6b6-44f0-473c-8757-5fc582dde1e5" /><br>
      <strong>Orçamento</strong><br>
      <sub>Teto de gastos, saldo e despesas pagas/pendentes</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Tarefas" src="https://github.com/user-attachments/assets/1ba7b4de-43a6-4b65-8216-6576e4ac695a" /><br>
      <strong>Tarefas</strong><br>
      <sub>Prazos e tags visuais de prioridade</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Meus Fornecedores" src="https://github.com/user-attachments/assets/a240e0e7-e09f-46dd-af01-be4f40334e5f" /><br>
      <strong>Meus Fornecedores</strong><br>
      <sub>Status de contratação e disponibilidade</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Conversa com Fornecedor" src="https://github.com/user-attachments/assets/4c9d1c6e-1fdc-4f17-bde9-a81c9f77e6a2" /><br>
      <strong>Chat e Proposta</strong><br>
      <sub>Negociação e aceite de orçamento no chat</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Decoração" src="https://github.com/user-attachments/assets/5adaa936-9795-434b-a5d4-6a2da24fece6" /><br>
      <strong>Decoração</strong><br>
      <sub>Paleta da festa e moodboard de referências</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Checklist" src="https://github.com/user-attachments/assets/46f023b6-025e-410b-8991-07df12b68ea7" /><br>
      <strong>Checklist Cronológico</strong><br>
      <sub>Verificação 1 semana antes, 1 dia antes e no dia</sub>
    </td>
    <td align="center" width="25%"></td>
  </tr>
</table>

<hr>

<!-- BLOCO 5 -->
<h2 id="bloco-5-fornecedores">05. Bloco 5 — Fluxo de Fornecedores</h2>
<p>
  <strong>O que foi desenvolvido:</strong> Experiência dedicada aos profissionais e empresas de eventos. Contempla o cadastro comercial com categoria e portfólio, painel de gestão com chave de visibilidade da vitrine online e métricas de novos orçamentos, calendário mensal de disponibilidade (diferenciando datas reservadas e em negociação) e chat comercial com edição de proposta.
</p>
<table>
  <tr>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Cadastro de fornecedor" src="https://github.com/user-attachments/assets/b4480af2-7a1f-499b-a4b9-c0f7e607c873" /><br>
      <strong>Cadastro Profissional</strong><br>
      <sub>Dados do negócio, categoria e foto de portfólio</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Painel do fornecedor" src="https://github.com/user-attachments/assets/8e8402dc-a71a-41e2-9c34-1946d1177513" /><br>
      <strong>Painel do Fornecedor</strong><br>
      <sub>Controle de vitrine online e solicitações</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Minha Vitrine (1)" src="https://github.com/user-attachments/assets/691b2c16-7173-4ba1-b627-ff05d12e744b" /><br>
      <strong>Minha Vitrine</strong><br>
      <sub>Exibição dos serviços</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Minha Vitrine" src="https://github.com/user-attachments/assets/4a528097-a4d4-4408-ae75-8687fa1f3506" /><br>
      <strong>Minha Agenda</strong><br>
      <sub>Calendário de datas reservadas e em negociação</sub>
    </td>
    <td align="center" width="25%">
      <img width="360" alt="Bella&#39;s Festas · Conversa com Fornecedor (1)" src="https://github.com/user-attachments/assets/5916d1a2-345b-46b3-88d9-073a76f0e2a3" /<br>
      <strong>Chat de Atendimento</strong><br>
      <sub>Envio e edição de orçamento ao cliente</sub>
    </td>
  </tr>
</table>
