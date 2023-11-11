# Padrões de Linting no Projeto

O linting é uma prática essencial para manter um código limpo, consistente e livre de erros. No nosso projeto, utilizamos ESLint para garantir a qualidade e padronização do código TypeScript.
<br><br>

## Comandos no Package.json

Nossos scripts npm facilitam a execução do linting no projeto. Os comandos mais comuns são:

#### Executar Lint e Verificar Erros

```bash
yarn lint
```
Este comando executa o lint no projeto, verificando a presença de erros. Lembre-se de que não toleramos avisos no nosso código.

#### Corrigir Automaticamente Problemas de Lint
```bash
yarn lint:fix
```
Este comando corrige automaticamente alguns problemas de lint no código, promovendo uma correção consistente.

> **Obs**: Lembre-se de que o linting é parte integrante do nosso fluxo de integração contínua (CI). Se houver erros ou avisos de lint, o pipeline CI falhará, incentivando práticas de código limpo e consistentes.

<br>

## Configuração (.eslintrc.json)

Nosso arquivo de configuração do ESLint (\`.eslintrc.json\`) define regras específicas para garantir a consistência do código. Algumas das regras mais importantes incluem:

#### Evite Variáveis Não Utilizadas
Regra: `@typescript-eslint/no-unused-vars`

Esta regra adverte sobre a presença de variáveis não utilizadas no código. Garante que todas as variáveis declaradas são realmente usadas, promovendo um código mais limpo e eficiente.

#### Ponto e Vírgula Opcionais
Regra: `semi`

Esta regra define se o uso de ponto e vírgula no final de uma instrução é opcional ou proibido. Mantê-lo consistente em todo o código ajuda na leitura e evita erros sutis.

#### Indentação Padrão de 2 Espaços
Regra: `indent`

Estabelece a convenção de que a indentação no código deve consistir em dois espaços. Consistência na formatação torna o código mais legível e fácil de entender.

#### Espaçamento em Objetos Literais
Regra: `object-curly-spacing`

Esta regra define a preferência por espaçamento consistente em objetos literais. Adiciona ou remove espaços ao redor das chaves, mantendo uma aparência uniforme.

#### Evite Tipos Explícitos "any"
Regra: `@typescript-eslint/no-explicit-any`

Adverte sobre o uso explícito do tipo "any" em declarações de variáveis. Incentiva o uso de tipos mais específicos para garantir segurança de tipo.

#### Aspas Simples para Strings
Regra: `@typescript-eslint/quotes`

Define o estilo de aspas preferido para strings. Neste caso, adota o uso consistente de aspas simples para promover uniformidade no código.
<br><br>

## ESLint (extensão para VS Code)

É altamente recomendável instalar a extensão ESLint para o Visual Studio Code, fornecida pela Microsoft. Essa extensão destaca erros e avisos diretamente no editor, proporcionando uma experiência mais eficiente durante o desenvolvimento.

Além disso, em conjunto com o arquivo '.vscode/settings.json', a extensão permite a execução automática das correções de lint no momento em que um arquivo é salvo.

Lembre-se de que essas regras são essenciais para manter nosso código limpo e consistente. Recomendamos seguir estas práticas durante o desenvolvimento.
