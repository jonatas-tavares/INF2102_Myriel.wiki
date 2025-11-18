Este manual descreve como utilizar as funcionalidades do sistema Myriel para cada tipo de usuário, seguindo a estrutura de tarefas e exceções.

---
## Para Gestores de Contratos (Administrator)

Este perfil possui acesso a todas as funcionalidades do sistema.

### Guia de Instruções: Módulo de Imóveis e Lojas
**Para CADASTRAR UM NOVO IMÓVEL faça:**
*   **Passo 1:** No menu lateral, clique em `Imóveis` > `Novo Imóvel`.
*   **Passo 2:** Preencha o formulário com os dados do imóvel (nome, endereço, etc.).
*   **Passo 3:** Associe um proprietário já cadastrado ao imóvel.
*   **Passo 4:** Clique em `Salvar`.

**Exceções ou potenciais problemas:**
*   **Se** o proprietário desejado não estiver cadastrado, **então faça:** você será redirecionado para a página de cadastro de proprietários para que possa adicioná-lo antes de concluir o cadastro do imóvel.

---
**Para GERENCIAR UMA LOJA/LOTE faça:**
*   **Passo 1:** Acesse a página de um imóvel específico.
*   **Passo 2:** Na seção `Lotes/Lojas`, utilize os botões para `Adicionar um novo lote`, `Editar` um existente ou `Desativar` um lote que não está mais em uso.
*   **Passo 3:** Para cada lote, você pode também gerenciar `Fotos` e `Documentos` associados.

---
### Guia de Instruções: Módulo de Contratos
**Para CRIAR UM NOVO CONTRATO DE LOCAÇÃO faça:**
*   **Passo 1:** Navegue até a página do lote/loja que será alugado e clique em `Novo Contrato`.
*   **Passo 2:** Preencha todos os dados do contrato, como locatário, datas de início e fim, valores, e o índice de reajuste (INSEE).
*   **Passo 3:** Anexe os documentos pertinentes ao contrato (ex: comprovante de residência, RG).
*   **Passo 4:** Clique em `Salvar` para que o contrato seja ativado no sistema.

---
**Para ENCERRAR UM CONTRATO faça:**
*   **Passo 1:** Na página de detalhes do contrato que deseja finalizar, clique no botão `Encerrar Contrato`.
*   **Passo 2:** Informe a data de encerramento e o motivo.
*   **Passo 3:** O sistema irá atualizar o status do contrato para "Encerrado" e o lote associado voltará ao status de "Disponível".

---
### Guia de Instruções: Módulo Financeiro
**Para GERENCIAR FATURAS (CONTAS) faça:**
*   **Passo 1:** Acesse `Financeiro` > `Contas` para visualizar a lista de todas as faturas geradas.
*   **Passo 2:** Utilize os filtros no topo da página para buscar por faturas específicas (por data, status, etc.).
*   **Passo 3:** Na lista de faturas, você pode selecionar múltiplas faturas para `Unir PDFs` em um único documento ou `Exportar os dados para CSV`.
*   **Passo 4:** Para uma fatura individual, você pode `Registrar Pagamento`, `Editar`, `Gerar PDF novamente` ou `Excluir`.

---
**Para GERENCIAR TRANSAÇÕES AVULSAS faça:**
*   **Passo 1:** Acesse `Financeiro` > `Transações`.
*   **Passo 2:** Clique em `Nova Transação` para registrar um crédito ou débito que não esteja ligado a uma fatura mensal.
*   **Passo 3:** Preencha os dados, o valor e associe a um contrato, se aplicável.

---
**Para CONSULTAR EXTRATOS (STATEMENTS) faça:**
*   **Passo 1:** Vá para `Financeiro` > `Extratos`.
*   **Passo 2:** Selecione o contrato e o período desejado para gerar o extrato financeiro detalhado.

---
### Guia de Instruções: Módulos Adicionais
**Para GERENCIAR APÓLICES DE SEGURO faça:**
*   **Passo 1:** Acesse a página de um contrato e navegue até a aba `Seguros`.
*   **Passo 2:** Clique em `Adicionar Seguro` para registrar uma nova apólice, preenchendo os dados da seguradora, número da apólice e vigência.

---
**Para GERAR RELATÓRIOS faça:**
*   **Passo 1:** No menu, acesse `Relatórios`.
*   **Passo 2:** Escolha o tipo de relatório desejado: `Contas em Aberto`, `Contas Atrasadas` ou `Relatório Geral`.
*   **Passo 3:** Aplique os filtros necessários para visualizar os dados.

---
**Para GERENCIAR USUÁRIOS DO SISTEMA faça:**
*   **Passo 1:** Acesse `Admin` > `Usuários`.
*   **Passo 2:** Nesta tela, você pode `Criar`, `Editar` ou `Excluir` perfis de usuário e definir suas permissões atribuindo-os aos grupos correspondentes.

---
## Para Operadores Financeiros (Operator)

### Guia de Instruções
**Para GERAR FATURAS EM LOTE faça:**
*   **Passo 1:** No menu lateral, acesse `Financeiro` > `Geração de Faturas`.
*   **Passo 2:** Selecione o mês de referência para a geração.
*   **Passo 3:** Clique em `Gerar Faturas para todos os contratos ativos`.
*   **Passo 4:** O sistema irá processar e criar as faturas, que ficarão disponíveis para consulta em `Financeiro` > `Contas`.

---
**Para REGISTRAR UM PAGAMENTO faça:**
*   **Passo 1:** Acesse a fatura desejada na lista em `Financeiro` > `Contas`.
*   **Passo 2:** Clique no botão `Registrar Pagamento`.
*   **Passo 3:** Informe a data e o valor que foi pago.
*   **Passo 4:** O status da fatura será atualizado automaticamente.

**Exceções ou potenciais problemas:**
*   **Se** for registrado um pagamento parcial, **então** o status da fatura permanecerá como `Parcialmente Paga` até que o valor total seja quitado.

---
## Para Locatários (Tenant)

### Guia de Instruções
**Para ACESSAR O PORTAL DO CLIENTE faça:**
*   **Passo 1:** Utilize o link de acesso que foi enviado para o seu e-mail de cadastro.
*   **Passo 2:** Faça o login utilizando seu usuário e senha.

---
**Para VISUALIZAR E BAIXAR UMA FATURA faça:**
*   **Passo 1:** Na página inicial do portal, você encontrará um resumo de suas faturas recentes e vencidas.
*   **Passo 2:** Clique em `Ver Detalhes` na fatura que deseja consultar.
*   **Passo 3:** Na página de detalhes da fatura, clique no botão `Baixar PDF`.

**Exceções ou potenciais problemas:**
*   **Se** a fatura estiver vencida, **é porque** o prazo de pagamento expirou, e um aviso será exibido em destaque na tela.

---
## Para Proprietários (Owner/Landlord)

### Guia de Instruções
**Para ACOMPANHAR O RENDIMENTO DE SUAS PROPRIEDADES faça:**
*   **Passo 1:** Acesse o Portal do Cliente com seu usuário e senha.
*   **Passo 2:** No painel principal, visualize um resumo geral dos recebimentos e a taxa de ocupação de seus imóveis.
*   **Passo 3:** Para uma visão mais detalhada, navegue até a seção `Meus Imóveis`, onde poderá ver o status de cada lote, o histórico de contratos e os pagamentos recebidos.