# Documentação Técnica do Projeto

Esta seção da Wiki se destina a pessoas que queiram reutilizar, total ou parcialmente, o seu programa.

## Especificação de requisitos funcionais e não-funcionais do software

Este documento detalha os requisitos funcionais, regras de negócio e requisitos não-funcionais do software Myriel.

### Requisitos Funcionais (RF)

* **RF01:** O sistema deve permitir o gerenciamento de Usuários, incluindo a associação de um ou mais papéis (Administrador, Locatário, Proprietário, etc.).  
* **RF02:** O sistema deve permitir o gerenciamento de Imóveis (cadastro, edição, desativação).  
* **RF03:** O sistema deve permitir o gerenciamento de Lotes (cadastro, edição, desativação), associando-os a um imóvel.  
* **RF04:** O sistema deve permitir o gerenciamento de Contratos de Locação (criação, edição), associando um locatário a um ou mais lotes.  
* **RF05:** O sistema deve permitir o registro de contratos vigentes (antigos) que não necessitam de cálculo pro-rata na primeira fatura.  
* **RF06:** O sistema deve fornecer uma "Área do Cliente" onde o locatário pode consultar seus contratos, faturas, dados financeiros, contatos e mensagens.  
* **RF07:** O sistema deve fornecer um atalho ("+") no formulário de criação de imóvel para cadastrar um novo usuário com o papel "Proprietário".  
* **RF08:** O sistema deve permitir que proprietários visualizem os dados apenas dos imóveis dos quais são donos.  
* **RF09:** O sistema deve permitir que locatários visualizem apenas os seus próprios contratos e dados financeiros.  
* **RF10:** O sistema deve gerar automaticamente as faturas (primeira, recorrentes e última) com base nas datas e regras do contrato e do imóvel.  
* **RF11:** O sistema deve permitir que faturas sejam verificadas, corrigidas e regeradas no período entre a geração e a publicação.  
* **RF12:** O sistema deve aplicar reajustes contratuais, calculando o novo valor e gerando os acertos retroativos.  
* **RF13:** O sistema deve manter um histórico de índices e de reajustes aplicados a cada contrato.  
* **RF14:** O sistema deve permitir o gerenciamento de Transações (Criar, Deletar, Cancelar, Atualizar), com permissão restrita.  
* **RF15:** O sistema deve exibir um extrato financeiro detalhado, mostrando faturas e pagamentos.  
* **RF16:** O sistema deve permitir a filtragem do extrato financeiro por múltiplos critérios (Contrato, Locatário, Estado, etc.).  
* **RF17:** O sistema deve sinalizar visualmente quais faturas estão com pagamento atrasado.  
* **RF18:** O sistema deve exibir um Dashboard com indicadores visuais (saldos pendentes, rendimento total, aluguéis expirando, balanço mensal).  
* **RF19:** O sistema deve gerar Relatórios (quantidade de lotes, projeção monetária, superfície alugada, preço/m²).  
* **RF20:** O sistema deve permitir o gerenciamento de documentos de État des Lieux (Vistoria), associando-os a um contrato.  
* **RF21:** O sistema deve permitir renomear cômodos e reordenar elementos dentro de um documento de Vistoria.

### Regras de Negócio (RN)

#### Validação de Dados e Entidades

* **RN01:** O code postal de um usuário deve ser estritamente composto por 5 dígitos.  
* **RN02:** O code postal de um imóvel deve ser estritamente composto por 5 dígitos.  
* **RN03:** Um proprietário de imóveis com lotes alugados não pode ser desativado/excluído.  
* **RN04:** O sistema deve distinguir o papel "PROPRIETAIRE" (acesso consultivo) do "BAILLEUR" (administrador de contratos).  
* **RN05:** Um imóvel não pode ter mais do que um proprietário.  
* **RN06:** A data de construção de um imóvel não pode ser posterior à sua data de renovação.  
* **RN07:** Somente usuários do tipo "Proprietário" podem ser donos de um imóvel.  
* **RN08:** Um imóvel com lotes ativos não pode ser desativado.  
* **RN09:** Um lote deve pertencer a um e apenas um imóvel.  
* **RN10:** Um lote com faturas pendentes de pagamento não pode ser desativado.

#### Regras de Contrato

* **RN11:** O contrato pode conter mais de um lote, desde que sejam no mesmo imóvel.  
* **RN12:** O contrato não pode conter lotes indisponíveis.  
* **RN13:** O contrato deve ter apenas um locatário principal, mas pode conter diversos co-locatários.  
* **RN14:** A data de início (Date de debut du bail) deve ser igual ou maior que a data de assinatura do contrato.  
* **RN15:** A data de fim do contrato deve ser maior que a data de início.  
* **RN16:** A data de primeiro faturamento (Date de début de facturation) deve ser igual ou maior que a data de início do contrato.  
* **RN17:** A data de saída efetiva deve ser maior que a data de entrada.  
* **RN18:** A data de assinatura do aluguel pode ser antes ou igual à data de entrada.

#### Regras de Faturamento e Cálculo

* **RN19:** A primeira fatura deve ser calculada pro-rata aos dias de ocupação.  
* **RN20:** A última fatura deve ser calculada pro-rata.  
* **RN21:** O cálculo pro-rata (na entrada ou saída) deve considerar os meses com 30 dias.  
* **RN22:** O aluguel deve ser reajustado anualmente na data de aniversário do contrato, com base no índice de referência (ex: ILC).  
* **RN23:** O reajuste entra em vigor na data de aniversário, mas só é aplicado a partir da publicação oficial do índice, gerando um acerto retroativo.  
* **RN24:** O dia de geração de todas as faturas ligadas a um imóvel é, por padrão, o dia 20 de todo o mês.  
* **RN25:** O dia de publicação de todas as faturas ligadas a um imóvel é, por padrão, o dia 25 de todo o mês.  
* **RN26:** O dia limite de pagamento de todas as faturas ligadas a um imóvel é, por padrão, o dia 5 de todo o mês.  
* **RN27:** Regra de IPTU Provisional: Deve ser faturado como uma linha suplementar na fatura regular e ter uma fatura de regularização em setembro.  
* **RN28:** Regra de IPTU Não Provisional: Deve ser faturado em uma fatura à parte emitida em setembro com o valor anual.  
* **RN29:** A primeira fatura de transação é gerada na data de "debut" da transação.

#### Regras de Interface e Visualização

* **RN30:** O filtro "Location" (Contrato) no extrato só deve ser visível se o usuário possuir mais de um contrato.  
* **RN31:** O usuário \[Locataire\] não deve ver o filtro "Locataire" em sua visão de finanças.  
* **RN32:** Por padrão, o sistema deve ordenar faturas e pagamentos por data de geração (crescente).

#### Regras de Vistoria (État des Lieux)

* **RN33:** Um documento de État des Lieux deve estar associado a um contrato de locação.  
* **RN34:** Um documento de État des Lieux deve ser do tipo Entrada (Entrée) ou Saída (Sortie).  
* **RN35:** A data de saída em um documento de vistoria (tipo Saída) deve ser maior que a data de entrada do documento de vistoria (tipo Entrada) do mesmo contrato.  
* **RN36:** A data de saída no documento de vistoria deve ser maior que a data de saída prevista no contrato.  
* **RN37:** O sistema deve oferecer suporte imediato para vistoria de cômodos com 4 paredes.

### Requisitos Não-Funcionais (RNF)

* **RNF01 (Segurança/Autenticação):** Uma senha de login deve ter no mínimo 8 caracteres.  
* **RNF02 (Segurança/Autenticação):** A senha precisa conter no mínimo: 1 letra minúscula, 1 maiúscula, 1 dígito e 1 caracter especial.  
* **RNF03 (Segurança/Autenticação):** Uma senha de login não pode ter os últimos 2 caracteres como numéricos.  
* **RNF04 (Segurança/Autenticação):** A senha de login de um usuário não tem data de expiração.  
* **RNF05 (Usabilidade/Autenticação):** Deve existir a opção “Mot de passe oublié?” (Esqueci minha senha) para recuperação de acesso.  
* **RNF06 (Usabilidade/Autenticação):** Ao criar um usuário, uma senha aleatória gerada pelo sistema será enviada para o email cadastrado.  
* **RNF07 (Usabilidade/Autenticação):** Ao efetuar o primeiro login, o sistema deve oferecer a opção para o usuário trocar sua senha.  
* **RNF08 (Segurança/Autorização):** O sistema deve garantir que apenas usuários autenticados e autorizados acessem as funcionalidades, de acordo com seu papel (RBAC), conforme a matriz de permissões definida.  
* **RNF09 (Segurança/Autorização):** O acesso para visualização de transações deve ser restrito por papel (ex: \[LOCATAIRE\] vê apenas as suas, \[GESTIONNAIRE\] não vê transações, \[OPERATEUR\] vê todas).  
* **RNF10 (Segurança/Autorização):** Apenas o usuário \[OPERATEUR\] pode gerenciar (Criar/Deletar/Cancelar/Atualizar) transações.  
* **RNF11 (Segurança/Autorização):** A funcionalidade de exportação para contabilidade (CSV) deve ser disponível apenas para os papéis OPERATEUR e ADMINISTRATEUR SYSTEME.  
* **RNF12 (Segurança/Autorização):** O acesso ao (PLAN COMPTABLE) deve ser restrito apenas ao papel ADMINISTRATEUR para atualizações.  
* **RNF13 (Compatibilidade):** O sistema deve ser acessível através de qualquer navegador web moderno (Chrome, Firefox, Safari, Edge).  
* **RNF14 (Performance):** O tempo de resposta para qualquer requisição interativa não deve exceder 2 segundos.  
* **RNF15 (Segurança):** Todos os dados sensíveis, como senhas de usuários, devem ser armazenados de forma criptografada no banco de dados.

## Descrição da Arquitetura

O projeto Myriel é desenvolvido utilizando a arquitetura Monolítica com o framework Django. A estrutura segue o padrão Model-View-Template (MVT) do Django.

-   **Model:** Define a estrutura dos dados, representada pelas classes no arquivo `project/models.py`. Utiliza o ORM do Django para mapear os objetos Python para tabelas do banco de dados.
-   **View:** Contém a lógica de negócio. Processa as requisições HTTP, interage com os Models e renderiza os Templates. As views estão localizadas em `project/views/`.
-   **Template:** Camada de apresentação, escrita em HTML com a linguagem de template do Django. Os arquivos estão em `templates/`.

### Estrutura de Aplicações (Django Apps)
O projeto é modularizado nas seguintes aplicações Django, conforme definido em `locaux/settings.py`:
-   `project`: A aplicação principal que contém a maior parte da lógica de negócio e os modelos de dados centrais.
-   `logger`: Uma aplicação dedicada para registrar eventos e atividades importantes no sistema.
-   `scheduler`: Aplicação responsável por gerenciar tarefas agendadas, como a geração automática de faturas.
-   `mailer`: Gerencia o envio de e-mails transacionais.

A interação entre os componentes pode ser visualizada no diagrama abaixo:

```mermaid
graph TD
    subgraph "Browser do Usuário"
        A[Requisição HTTP]
    end

    subgraph "Servidor Web (Nginx)"
        B(Nginx)
    end

    subgraph "Aplicação Django (Gunicorn)"
        C(Gunicorn)
        D(Django Core)
        E[project app]
        F[scheduler app]
        G[logger app]
        H[mailer app]
    end

    subgraph "Banco de Dados"
        I(PostgreSQL)
    end

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    D --> G
    D --> H
    E --> I
    F --> I
    G --> I
    H --> I
```

### Modelo de Dados Principais
O coração do sistema é seu modelo de dados, definido em `project/models.py`. As entidades principais e seus relacionamentos são:

```mermaid
erDiagram
    USER ||--o{ PERSON : "é"
    USER ||--o{ PROPERTY : "possui"
    PERSON ||--o{ CONTRACT : "é locatário em"
    PROPERTY ||--|{ STORE : "contém"
    STORE ||--o{ CONTRACTED_STORE : "faz parte de"
    CONTRACT ||--|{ CONTRACTED_STORE : "inclui"
    CONTRACT ||--o{ BILL : "gera"
    CONTRACT ||--o{ TRANSACTION : "pode ter"

    USER {
        string username
        string role
        string status_account
        string accounting_number
    }
    PERSON {
        string person_type
    }
    PROPERTY {
        string name
        string address
    }
    STORE {
        string name
        string store_type
    }
    CONTRACT {
        date start_date
        date end_date
        float montant
    }
    BILL {
        float total_amount
        string status
        date due_date
    }
    TRANSACTION {
        string description
        float amount
    }
```

-   **User**: Modelo de usuário customizado que herda do `AbstractUser` do Django.
-   **Person**: Representa uma entidade física ou jurídica, conectada a um `User`.
-   **Property**: Representa um imóvel, associado a um `User` (proprietário).
-   **Store**: Representa uma unidade individual dentro de uma `Property`.
-   **Contract**: O contrato de locação, conectando um `Tenant` (Pessoa) a um ou mais `Store`s.
-   **Bill**: Fatura gerada para um `Contract`.
-   **Transaction**: Operações financeiras avulsas.
-   **AlternateTIMELINE**: Modelo utilitário para testes de funcionalidades baseadas em tempo.

## Modelo Funcional do Software

Esta seção descreve os principais processos de negócio implementados no sistema.

### Fluxo de Geração de Fatura Mensal

O processo de faturamento é uma das funcionalidades centrais do Myriel e é executado automaticamente pela aplicação `scheduler`.

1.  **Agendamento (Scheduler):**
    *   Uma tarefa (`job`) é configurada no `django-apscheduler`.
    *   Por padrão, esta tarefa é executada no dia 20 de cada mês (conforme RN24).

2.  **Execução da Tarefa:**
    *   A tarefa busca todos os `Contratos` que estão com o status "Ativo".
    *   Para cada contrato, o sistema verifica se a data de faturamento corresponde ao período atual.

3.  **Cálculo da Fatura:**
    *   O sistema calcula o valor base do aluguel.
    *   **Cálculo Pro-rata:** Se for a primeira ou a última fatura do contrato, o valor é calculado proporcionalmente (pro-rata) aos dias de ocupação no mês (RN19, RN20).
    *   **Reajustes:** O sistema verifica se há reajustes anuais a serem aplicados com base no índice INSEE (RN22, RN23). Se houver, o valor é corrigido e acertos retroativos podem ser gerados.
    *   **Taxas Adicionais:** Encargos como IPTU são adicionados conforme as regras (RN27, RN28).

4.  **Criação do Objeto `Bill`:**
    *   Um novo registro é criado na tabela `Bill` com o status inicial (ex: "Aguardando Publicação").
    *   O valor total, data de vencimento (conforme RN26) e o contrato associado são salvos.

5.  **Publicação e Notificação:**
    *   No dia da publicação (por padrão, dia 25 - RN25), o status da fatura é alterado para "Em Aberto".
    *   O sistema (através da app `mailer`) pode ser configurado para notificar o locatário por e-mail sobre a nova fatura.

## Sobre o código

-   **Linguagem:** Python 3.9+
-   **Framework Principal:** Django 4.2.16
-   **Banco de Dados:** PostgreSQL (via `psycopg2`)
-   **Agendamento de Tarefas:** `APScheduler` (via `django-apscheduler`)
-   **Manipulação de Dados:** `pandas` e `numpy`.
-   **Geração de PDF:** `fpdf` e `reportlab`.
-   **Frontend:** HTML, CSS (Bootstrap 5), JavaScript.
-   **Servidor de Aplicação:** `gunicorn`.
-   **Gerenciamento de Dependências:** As dependências do projeto estão listadas no arquivo `requirements.txt`.

### Testes

O projeto possui uma suíte de testes abrangente localizada em `Locaux_project/project/tests/` e `Locaux_project/scheduler/tests/`. Para executar todos os testes, utilize o seguinte comando na pasta `Locaux_project`:

```bash
python manage.py test
```

### Convenções de Código e Commits

-   **Estilo de Código:** O projeto segue as convenções da **PEP 8**. Recomenda-se o uso de um linter como `flake8` para garantir a consistência antes de submeter o código.
-   **Mensagens de Commit:** Adote o padrão [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). Isso ajuda a manter um histórico de commits legível e facilita a automação de versionamento. Exemplos:
    *   `feat: Adiciona funcionalidade de exportação de faturas para CSV`
    *   `fix: Corrige cálculo pro-rata para meses com 31 dias`
    *   `docs: Atualiza a documentação técnica com o modelo funcional`
