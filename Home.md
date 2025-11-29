## Myriel

**Myriel** é um Software de Gestão de Negócios, especificamente um Sistema de Informação Gerencial (SIG) voltado para o nicho de mercado de administração imobiliária. Ele funciona como uma plataforma especializada para automatizar processos e centralizar informações operacionais de empresas que gerenciam contratos de locação em empreendimentos comerciais.

### Funções Específicas
*   **Gestão de Entidades:** Cadastro e administração detalhada de imóveis, lotes, locatários (Tenants) e proprietários (Owners/Landlords).
*   **Gerenciamento de Contratos de Locação:** Criação, armazenamento e controle de todos os aspectos dos contratos, incluindo datas de vigência, valores e cláusulas de reajuste.
*   **Controle Financeiro Automatizado:** Geração automática de faturas mensais, controle de pagamentos e gestão de transações financeiras.
*   **Controle de Acesso Baseado em Papéis (Role-Based Access Control):** A plataforma possui um robusto sistema de permissões com papéis predefinidos (ex: Administrator, Operator, Property Manager, Tenant), garantindo que cada usuário acesse apenas as informações e funcionalidades pertinentes à sua função.
*   **Portal do Cliente:** Oferece uma área dedicada para que locatários e proprietários possam consultar seus contratos, visualizar o histórico de faturas e acompanhar as informações financeiras relacionadas às suas propriedades.

### Público-Alvo
O programa foi desenvolvido para atender a diferentes perfis de usuários envolvidos na gestão de imóveis comerciais. Cada papel possui um conjunto específico de permissões para garantir a segurança e a integridade dos dados:

*   **Usuários Corporativos:**
    *   **Gestores de Contratos e Administradores (Administrator):** Têm a capacidade de administrar integralmente os dados de Imóvel, Lote e Locação. Possuem acesso de leitura aos módulos financeiros (Finança, Transação) e de acompanhamento (Inventário, Vistoria). Ideal para usuários responsáveis pelo cadastro e gestão de novos ativos e contratos.
    *   **Operadores Financeiros (Operator):** Atuam diretamente nos módulos financeiros, com permissão para ler e escrever dados em Finança e Transação. Possuem acesso de leitura aos módulos de cadastro (Imóvel, Lote, Locação) e acompanhamento (Inventário, Vistoria). Focado em usuários responsáveis pela gestão financeira.
    *   **Gerentes de Propriedade (Property Manager):** Administram os módulos de Inventário e Vistoria. Possuem acesso de leitura em Imóvel e Lote, e um acesso restrito às informações financeiras para acompanhar o status dos imóveis que gerenciam.
    *   **Administradores de Sistema (System Administrator):** Focados na gestão de usuários do sistema ("backoffice"). Têm acesso de leitura geral a todos os módulos de negócio, mas só podem modificar informações no módulo de Usuário. Não possuem permissão para alterar dados de negócio.

*   **Clientes Finais:**
    *   **Locatários (Tenant):** Acessam o sistema através do Portal do Cliente, onde têm acesso limitado de leitura às informações de seus próprios contratos, lotes, faturas e vistorias.
    *   **Proprietários de Imóveis (Owner/Landlord):** Possuem um acesso de consulta geral a todos os módulos relacionados às suas propriedades, permitindo-lhes acompanhar o rendimento e a situação de seus ativos através do Portal do Cliente.

*   **Papéis Internos (Não de Negócio):**
    *   **Debug:** Um papel para desenvolvedores com acesso total de leitura e escrita sobre todos os dados do sistema, destinado exclusivamente para fins de depuração.

### Natureza do Programa
O software classifica-se como uma **prova de conceito completa** de um sistema de gestão imobiliária, atuando como uma ferramenta utilitária atualmente em estágio de desenvolvimento e validação.

### Ressalvas
O modelo de negócio associado ao "Myriel" se baseia na propriedade intelectual do software. Portanto, o projeto não é de código aberto e seu código-fonte não pode ser disponibilizado publicamente, visando proteger a estratégia de monetização e a vantagem competitiva do produto.

---

*   [Visão de Projeto](https://github.com/jonatas-tavares/INF2102_Myriel/wiki/Visao-de-Projeto)
*   [Documentação Técnica do Projeto](https://github.com/jonatas-tavares/INF2102_Myriel/wiki/Documenta%C3%A7%C3%A3o-T%C3%A9cnica-do-Projeto)
*   [Manual de Utilização para Usuários Contemplados](https://github.com/jonatas-tavares/INF2102_Myriel/wiki/Manual-de-Utiliza%C3%A7%C3%A3o)
