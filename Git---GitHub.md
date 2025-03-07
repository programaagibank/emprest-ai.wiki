# Passo a Passo para o Fluxo de Trabalho Git e GitHub (Trabalho Direto nas Branches de Equipe) com Commits Padronizados e Atualização da Main

## 1. Configuração Inicial (Uma vez por membro da equipe):

Dentro da pasta, clique na barra de endereço ou navegação de pastas e digite cmd e dê o comando abaixo:
```sh
git clone https://github.com/programaagibank/emprest-ai.git
```

## 2. Fluxo de Trabalho Diário:

### Atualização da Branch Principal e das Branches de Equipe:
Mantenha as branches das equipes `main` atualizadas:

Para equipe 1:
```sh
git checkout main
git pull origin main
git checkout core-infra
git merge main
```

Para equipe 2:
```sh
git checkout main
git pull origin main
git checkout business-api
git merge main 
```

### Desenvolvimento:
- Faça as alterações necessárias diretamente na branch da sua equipe.

### Adição e Commit das Alterações:
Adicione e faça commit das alterações com mensagens descritivas, seguindo o padrão:
```sh
git add .
git commit -m "[tipo]:[emoji]: [descrição]"
```
#### Exemplos:
```sh
git commit -m "feat:sparkles: Adiciona funcionalidade de simulação de empréstimo"
git commit -m "fix:bug: Corrige erro na validação de dados do cliente"
git commit -m "docs:memo: Atualiza documentação da API"
```

### Envio das Alterações para o GitHub:
Envie as alterações para o repositório remoto:
Para equipe 1:
```sh
git push origin core-infra
```
Para equipe 2:
```sh
git push origin business-api
```

### Criação do Pull Request (PR):
Crie um PR no GitHub no final do dia:
- Para a Squad 1: de core-infra para `main`.

- Para a Squad 2: de business-api para `main`.

### Revisão do PR:
- Outros membros da equipe revisam o PR e fornecem feedback.
# Fluxo de Trabalho Git e GitHub Otimizado (Com Pulls Durante o Dia nas Branches de Equipe)

**Objetivo:** Permitir que as equipes trabalhem em paralelo nas suas branches, façam commits e pulls ao longo do dia na mesma branch de equipe, realizem o merge para a main no final do dia e mantenham a sincronização entre todos.

## 1. Configuração Inicial (Feita uma vez por membro da equipe)

Clone o repositório:

```sh
git clone https://github.com/programaagibank/emprest-ai.git
cd emprest-ai
```

## 2. Fluxo Diário de Trabalho

### 2.1. Atualização Inicial da main e da Branch da Equipe

No início do dia, sincronize com a main remota e prepare sua branch de equipe:

Para Equipe 1 (core-infra):

```sh
git checkout main
git pull origin main
git checkout core-infra
git pull origin core-infra  # Puxa alterações já existentes na branch remota
git merge main --no-ff     # Sincroniza com a main
```

Para Equipe 2 (business-api):

```sh
git checkout main
git pull origin main
git checkout business-api
git pull origin business-api  # Puxa alterações já existentes na branch remota
git merge main --no-ff        # Sincroniza com a main
```

**Nota:** O `git pull origin <branch>` é essencial aqui para garantir que você tenha as últimas alterações enviadas por outros membros da equipe antes de começar a trabalhar.

### 2.2. Desenvolvimento Durante o Dia

- Trabalhe na branch da sua equipe (`core-infra` ou `business-api`).
- Faça commits frequentes com mensagens padronizadas.

**Padrão de Commits:**

```sh
git add .
git commit -m "[tipo]:[emoji]: [descrição curta e clara]"
```

**Exemplos:**

```sh
git commit -m "feat:✨: Adiciona validação de entrada de dados"
git commit -m "fix:🐛: Corrige bug na chamada da API"
```

### 2.3. Sincronização Durante o Dia (Pull nas Branches de Equipe)

Como outros membros da equipe podem enviar commits para a mesma branch remota (`core-infra` ou `business-api`), sincronize seu repositório local periodicamente ou antes de cada push:

Para Equipe 1:

```sh
git pull origin core-infra
```

Para Equipe 2:

```sh
git pull origin business-api
```

**Se houver conflitos:** Resolva-os manualmente, commite as alterações e continue.

```sh
git add <arquivos-conflitantes>
git commit -m "merge:🔄: Resolve conflitos após pull"
```

**Dica:** Faça isso antes de enviar suas alterações para evitar rejeições no push.

### 2.4. Envio das Alterações para o GitHub

Após commits locais, envie para a branch remota:

Para Equipe 1:

```sh
git push origin core-infra
```

Para Equipe 2:

```sh
git push origin business-api
```

**Nota:** Se o push for rejeitado (non-fast-forward), faça um `git pull origin <branch>` primeiro, resolva conflitos se necessário, e tente novamente.

### 2.5. Criação e Revisão de Pull Requests (PRs)

No final do dia:

- Crie um PR no GitHub:
  - Equipe 1: De `core-infra` para `main`.
  - Equipe 2: De `business-api` para `main`.
- Descreva o PR com um resumo das mudanças.
- Solicite revisão dos colegas.
- Ajuste conforme feedback, enviando novos commits ao PR.

### 2.6. Merge do PR na main

Após aprovação, faça o merge do PR para a `main` no GitHub (usando "Merge Commit").

### 2.7. Sincronização Local Após o Merge

Atualize sua branch local com a main após o merge:

```sh
git checkout main
git pull origin main
git checkout <sua-branch>  # ex.: core-infra ou business-api
git pull origin <sua-branch>  # Puxa as últimas mudanças da branch remota
git merge main       # Sincroniza com a main
```

## 3. Integração entre as Squads:

### PRs entre Branches de Equipe:
- Quando necessário, crie PRs da branch da sua equipe para a branch da outra equipe:
  - Exemplo: PR de `squad1` para `squad2`.

### Resolução de Conflitos:
- Resolva conflitos de merge durante os PRs.

### Comunicação:
- Mantenha comunicação constante entre as equipes para coordenar as integrações.

## 4. Final do Dia:

### PRs Enviados:
- Certifique-se de que todos os PRs diários foram criados e enviados.

### Feedback:
- Comece a trabalhar nas alterações de feedback dos PRs.

### Branches Atualizadas:
- Certifique-se de que as branches das equipes foram atualizadas com a `main`.

## Dicas Adicionais:

### Padronização:
- Certifique-se de que todos os membros da equipe estejam familiarizados com conventional commits.

### Descrição Clara:
- Mantenha as descrições dos commits concisas e claras

### Revisão de Código:
- Faça revisões de código frequentes para garantir a qualidade do código e a consistência dos commits.

### Resolução de Conflitos:
- Resolva conflitos de merge imediatamente para evitar problemas futuros.

### Comunicação:
- Comunique-se regularmente com a equipe para manter todos informados sobre as alterações.

### Atualização Diária:
- Mantenha as branches locais atualizadas para evitar conflitos e garantir que todos estejam trabalhando com a versão mais recente do código.