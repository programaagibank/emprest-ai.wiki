# Squad 1: Foco no Core do Negócio e Infraestrutura

## Responsabilidades:

### Model (model):
- Definição e manutenção das entidades de negócio (Cliente, Emprestimo, Parcela, etc.).
- Garantir que as entidades estejam alinhadas com as regras de negócio e o esquema do banco de dados.

### Repository (repository):
- Implementação das operações de acesso aos dados (CRUD, queries específicas).
- Integração com o banco de dados para persistência e recuperação de informações.

### Server (server):
- Configuração do servidor e rotas (DataBaseConnection, Rotas, Servidor).
- Garantir que o servidor esteja funcionando corretamente e que as rotas estejam bem definidas.

### Banco de Dados (emprestai_db.sql):
- Manutenção do esquema do banco de dados.
- Definição de tabelas, índices, chaves primárias e estrangeiras.

### Config (config):
- Configurações da aplicação (conexão com o banco, variáveis de ambiente, etc.).
- Manutenção de arquivos de configuração, como Config.java.

### Configurações de Ambiente e Build:
- Manutenção de arquivos como .idea, gradle/wrapper, build.gradle, gradlew, gradlew.bat, settings.gradle, .gitignore.
- Garantir que o ambiente de desenvolvimento e build esteja configurado corretamente.

### Documentação:
- Atualização do ProcedimentoGit.md e README.md com informações sobre o funcionamento e lógicas do sistema.
- Documentação das regras de negócio e cálculos (seções 11 e 12 da documentação fornecida).

## Arquivos Principais:
- `src/main/java/br/com/emprestai/model/`
- `src/main/java/br/com/emprestai/repository/`
- `src/main/java/br/com/emprestai/server/`
- `src/main/java/br/com/emprestai/config/`
- `emprestai_db.sql`
- `README.md`

# Squad 2: Foco na Interface, Regras de Negócio e Integração

## Responsabilidades:

### Service (service):
- Desenvolvimento das regras de negócio e lógicas de processamento (CalculadoraService, ElegibilidadeService, etc.).
- Implementação dos cálculos financeiros (taxas, parcelas, margens consignáveis, etc.).
- Orquestração das chamadas entre os controllers e os repositories.

### Controller (controller):
- Criação das APIs e endpoints para comunicação com o frontend ou outros sistemas.
- Garantir que os endpoints estejam alinhados com as necessidades do negócio e sejam bem documentados.

### External (external):
- Adaptação de serviços externos, como o AnalisadorRiscoAdapter.
- Integração com APIs de terceiros (por exemplo, serviços de análise de crédito).

### Documentação:
- Documentação das rotas e funcionamento da API.
- Atualização da documentação relacionada à interface e integração (seções 5, 6, 7, 8, 9, 10 da documentação fornecida).

## Arquivos Principais:
- `src/main/java/br/com/emprestai/service/`
- `src/main/java/br/com/emprestai/controller/`
- `src/main/java/br/com/emprestai/external/`
- `README.md`

## Considerações finais:
- A divisão em Squads 1 e 2 visa otimizar o foco e a especialização, mas a colaboração e o aprendizado mútuo serão incentivados. As equipes compartilharão conhecimentos, experiências e desafios, promovendo um ambiente de crescimento e desenvolvimento contínuo.

- Cada squad terá sua branch e devem trabalhar em sincronia, utilizando conventional commits e em comunicação constante com a Squad 2 para evitar conflito de arquivos e integração correta entre os serviços.
