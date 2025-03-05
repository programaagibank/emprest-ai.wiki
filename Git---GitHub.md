# Passo a Passo para o Fluxo de Trabalho Git e GitHub (Trabalho Direto nas Branches de Equipe) com Commits Padronizados e Atualização da Main

## 1. Configuração Inicial (Uma vez por membro da equipe):

Dentro da pasta, clique na barra de endereço ou navegação de pastas e digite cmd e dê o comando abaixo:
```sh
git clone https://github.com/programaagibank/emprest-ai.git
```

## 2. Fluxo de Trabalho Diário:

### Atualização da Branch Principal e das Branches de Equipe:
Mantenha as branches das equipes (`squad1/develop1`, `squad2/develop2`) e a `main` atualizadas:
Para equipe 1:
```sh
git checkout main
git pull origin main
git checkout squad1 (ou develop1)
```

Para equipe 2:
```sh
git pull origin squad1
git checkout squad2 (ou develop2)
git pull origin squad2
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
git push origin squad1 (ou develop1)
```
Para equipe 2:
```sh
git push origin squad2 (ou develop2)
```

### Criação do Pull Request (PR):
Crie um PR no GitHub:
- Para a Squad 1: de `squad1` (ou `develop1`) para `main`.

- Para a Squad 2: de `squad2` (ou `develop2`) para `main`.

### Revisão do PR:
- Outros membros da equipe revisam o PR e fornecem feedback.
- Faça as alterações necessárias e atualize o PR.

### Merge do PR:
- Após a aprovação, um membro da equipe faz o merge do PR na branch `main`.

### Sincronização:
- Após o merge do PR, cada membro da equipe deve puxar as atualizações da branch `main` para seu repositório local.

### Atualização das Branches das Equipes com a Main:
Atualize as branches das equipes com as alterações da `main`:
Para equipe 1:
```sh
git checkout squad1 (ou develop1)
git merge main
git push origin squad1
```
```sh
Para equipe 2:
git checkout squad2 (ou develop2)
git merge main
git push origin squad2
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