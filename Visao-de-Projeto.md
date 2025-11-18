# Visão de Projeto

Esta seção contém cenários que orientam o projeto, uso e evolução do software Myriel.

## Cenário Positivo 1: Cadastro de um novo contrato

**Ator:** Alexandre, um Gestor de Contratos (Administrator).

Alexandre precisa registrar um novo contrato de locação para a "Loja de Sapatos XYZ" em um dos shoppings administrados pela empresa. Ele acessa o sistema Myriel, busca pelo imóvel vago e seleciona a opção "Novo Contrato". Preenche os dados do locatário, os valores de aluguel, condomínio e fundo de promoção, define a data de início e a duração do contrato de 5 anos. Anexa o documento do contrato assinado digitalmente. Ao salvar, o sistema automaticamente cria o cronograma de faturamento mensal e agenda o primeiro envio de fatura para o e-mail do locatário. Alexandre verifica no painel e confirma que o status do imóvel mudou para "Ocupado" e o contrato está ativo.

## Cenário Positivo 2: Consulta de faturas pelo locatário

**Ator:** Beatriz, proprietária da "Loja de Sapatos XYZ" (Tenant).

Beatriz recebe um e-mail notificando sobre a nova fatura de aluguel. Ela clica no link, que a direciona para o Portal do Cliente do Myriel. Após fazer login, ela visualiza a fatura do mês corrente com o detalhamento de todos os custos. Ela também navega para a seção "Histórico Financeiro", onde consegue ver todas as faturas anteriores, seus status de pagamento e baixar os comprovantes. Satisfeita, ela baixa a fatura atual em PDF para enviar ao seu departamento financeiro.

## Cenário Negativo 1: Tentativa de gerar fatura com dados desatualizados

**Ator:** Carlos, um Operador Financeiro (Operator).

Carlos está fazendo o fechamento do mês e tenta gerar manualmente uma fatura para um contrato específico que estava com uma pendência. Ao tentar gerar o documento, o sistema exibe um alerta informando que "Não é possível gerar a fatura, pois o índice de reajuste (IGP-M) do ano corrente ainda não foi cadastrado". O sistema não permite a geração do boleto com valores desatualizados, evitando um erro que poderia causar problemas financeiros e de relacionamento com o cliente. Carlos então vai para a seção de configuração de índices, insere o valor correto e consegue gerar a fatura sem mais problemas.

## Cenário Negativo 2: Acesso a informações não autorizadas

**Ator:** Fernando, um Gerente de Propriedade (Property Manager).

Fernando é responsável pelas vistorias e manutenção. Ele está curioso sobre os detalhes financeiros de um contrato de uma loja que ele inspecionou. Ele tenta acessar a aba "Detalhes Financeiros" do contrato no sistema. No entanto, o sistema exibe uma mensagem de "Acesso Negado", informando que seu perfil de "Gerente de Propriedade" não tem permissão para visualizar informações financeiras confidenciais, como valores de aluguel e histórico de pagamentos. A ação é registrada nos logs de auditoria do sistema. Isso garante a segurança e a confidencialidade dos dados, conforme as regras de negócio da empresa.
