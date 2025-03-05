# Padrão de Commits

## 1. Estrutura do Commit

O padrão segue o formato Conventional Commits, que é amplamente adotado na comunidade. A estrutura é:

```text
<tipo>(<escopo>): :emoji: <descrição>

[corpo opcional]

[rodapé opcional]
```

**Explicação:**
- **<tipo>**: Indica o tipo de mudança. Exemplos: feat, fix, docs, chore, etc.
- **(<escopo>)**: Define o escopo da mudança. Exemplos: docs, api, ui, config, etc.
- **:emoji:**: Adiciona um emoji para facilitar a identificação visual do tipo de commit.
- **<descrição>**: Descrição curta e clara da mudança.
- **[corpo opcional]**: Detalhes adicionais sobre a mudança.
- **[rodapé opcional]**: Informações como referências a issues ou breaking changes.

## 2. Tipos de Commits

Aqui estão os tipos mais comuns e seus significados:

| Tipo     | Emoji                   | Descrição                                                    |
|----------|-------------------------|--------------------------------------------------------------|
| feat     | `:sparkles:`             | Nova funcionalidade.                                         |
| fix      | `:bug:`                   | Correção de bugs.                                            |
| docs     | `:memo:`                  | Alterações na documentação.                                  |
| style    | `:art:`                   | Mudanças de formatação (espaços, vírgulas, etc.) que não afetam o código. |
| refactor | `:recycle:`               | Refatoração de código, sem adicionar funcionalidades ou corrigir bugs. |
| test     | `:white_check_mark:`      | Adição ou alteração de testes.                               |
| chore    | `:wrench:`                | Tarefas de manutenção (atualizações de dependências, configurações, etc.). |
| ci       | `:construction_worker:`   | Mudanças relacionadas à integração contínua (CI).            |
| perf     | `:zap:`                   | Melhorias de desempenho.                                     |
| build    | `:package:`               | Mudanças no processo de build ou em dependências externas.   |
| revert   | `:rewind:`                | Reverte um commit anterior.                                  |

## 1. Exemplos

- `feat(controller): :sparkles: Adicionado ClienteController para gerenciamento de clientes`
- `fix(service): :bug: Corrigido cálculo de elegibilidade no ElegibilidadeService`
- `docs(readme): :memo: Atualizado README com instruções de execução do projeto`
- `style(model): :art: Formatado código das classes de modelo (Cliente, Emprestimo, etc.)`
- `refactor(repository): :recycle: Simplificada lógica de persistência no EmprestimoRepositoryImpl`
- `test(controller): :white_check_mark: Adicionado teste unitário para EmprestimoController`
- `chore(deps): :wrench: Atualizada versão do Gradle para 7.4`
- `ci(github-actions): :construction_worker: Adicionado workflow para testes automatizados`
- `perf(service): :zap: Otimizado cálculo de parcelas no CalculadoraService`
- `build(gradle): :package: Configurado Gradle para gerar JAR executável`
- `revert(controller): :rewind: Revertida alteração que quebrou o ClienteController`
- `feat(database): :sparkles: Adicionada tabela de logs no arquivo emprestai_db.sql`
- `fix(auth): :lock: Corrigida validação de token no AnalisadorRiscoAdapter`
- `feat(ui): :sparkles: Adicionado endpoint para exibir status de empréstimo no EmprestimoController`
- `chore(config): :wrench: Adicionada variável de ambiente para conexão com o banco`
- `chore(deps): :wrench: Atualizada dependência do Jackson para a versão 2.13.0`
- `fix(security): :lock: Corrigida vulnerabilidade de SQL injection no EmprestimoRepository`
- `feat(i18n): :globe_with_meridians: Adicionado suporte a múltiplos idiomas nas mensagens de erro`
- `feat(logs): :memo: Adicionado sistema de logs para monitoramento de erros no Servidor`
- `chore(deploy): :rocket: Configurado pipeline de deploy para AWS`
