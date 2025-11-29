Esta seção contém cenários que orientam o projeto, uso e evolução do software Myriel.

## Cenário Positivo 1: Cadastro de um novo contrato

**Ator:** Alexandre, um Gestor de Contratos (Administrator).

Alexandre precisa registrar um novo contrato de locação para a "Loja de Sapatos XYZ" em um dos shoppings administrados pela empresa. Ele acessa o sistema Myriel, busca pelo imóvel vago e seleciona a opção "Novo Contrato". Preenche os dados do locatário, os valores de aluguel, condomínio e fundo de promoção, define a data de início e a duração do contrato de 5 anos. Anexa o documento do contrato assinado digitalmente. Ao salvar, o sistema automaticamente cria o cronograma de faturamento mensal e agenda o primeiro envio de fatura para o e-mail do locatário. Alexandre verifica no painel e confirma que o status do imóvel mudou para "Ocupado" e o contrato está ativo.

## Cenário Positivo 2: Consulta de faturas pelo locatário

**Ator:** Beatriz, proprietária da "Loja de Sapatos XYZ" (Tenant).

Beatriz recebe um e-mail notificando sobre a nova fatura de aluguel. Ela clica no link, que a direciona para o Portal do Cliente do Myriel. Após fazer login, ela visualiza a fatura do mês corrente com o detalhamento de todos os custos. Ela também navega para a seção "Histórico Financeiro", onde consegue ver todas as faturas anteriores, seus status de pagamento e baixar os comprovantes. Satisfeita, ela baixa a fatura atual em PDF para enviar ao seu departamento financeiro.

## Cenário Negativo 1: Limitação de Desempenho em Relatórios Grandes

**Ator:** Alexandre, um Gestor de Contratos (Administrator).

No final do ano, Alexandre tenta gerar um relatório financeiro consolidado para todos os imóveis da base, abrangendo milhares de transações e faturas. Após um longo tempo de processamento, o sistema apresenta uma tela de erro informando que o tempo limite foi excedido e que não foi possível gerar um relatório com um volume tão grande de dados de uma só vez. A mensagem sugere que ele aplique filtros para gerar relatórios menores, por imóvel ou por trimestre. Isso expõe uma limitação de performance do sistema ao lidar com exportações de dados em massa, forçando o usuário a contornar o problema quebrando uma tarefa grande em várias menores.

## Cenário Negativo 2: Limitação de Integração com Sistemas Externos

**Ator:** Carlos, um Operador Financeiro (Operator).

A empresa de Carlos contratou um novo software de contabilidade e ele foi encarregado de integrar o Myriel ao novo sistema. Ao acessar as configurações, ele descobre que o Myriel só oferece exportação de dados no formato CSV genérico e não possui uma API pública ou um conector dedicado para o software específico que a empresa adquiriu. Por causa dessa limitação, Carlos não consegue automatizar o fluxo de dados e precisa realizar a importação manualmente no outro sistema toda semana, um processo suscetível a erros.
