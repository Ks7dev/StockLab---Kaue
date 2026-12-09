# Melhorias da versão 1.5.2

Este documento registra as melhorias aplicadas na branch `Melhorias` a partir
da revisão de código do StockLab 1.5.1. Foram implementadas duas melhorias de
**alta prioridade**, descritas abaixo, além de um pequeno ajuste de versão.

## Resumo

| # | Melhoria | Prioridade | Situação |
|---|----------|------------|----------|
| 1 | Confirmação antes de excluir produto | Alta | Implementada |
| 2 | Busca sem diferenciar maiúsculas e acentos | Alta | Implementada |
| 3 | Testes automatizados das regras de estoque | — | Não implementada nesta branch |
| 4 | Guardar o ID do produto nas movimentações | — | Não implementada nesta branch |
| 5 | Guardar o estoque no servidor | — | Não implementada nesta branch |

## 1. Confirmação antes de excluir produto

### Problema (Alta prioridade)

Ao clicar em "Excluir" no catálogo, o produto era removido na hora, sem aviso.
Um clique errado apagava o item e não havia como desfazer.

### O que mudou

- "Excluir" agora abre uma janela de confirmação com o nome e o SKU do produto.
- A janela informa que a ação não pode ser desfeita e quantas movimentações o
  produto possui (ou que ele não possui nenhuma), deixando claro que o
  histórico é mantido.
- Botões: **Cancelar** (foco inicial; a tecla Esc também cancela) e
  **Excluir produto** (vermelho).
- Após confirmar, o aviso exibido é "Produto <nome> excluído." As movimentações
  continuam no histórico.

### Como foi feito

| Arquivo | Alteração |
|---------|-----------|
| `app.js` | `confirmRemoveProduct` abre o diálogo e `removeProduct` faz a exclusão após a confirmação |
| `index.html` | novo `<dialog id="delete-dialog">` |
| `styles.css` | `.button.danger` (botão vermelho) e `.delete-summary` (resumo do produto) |

### Roteiro de teste

1. Abra o StockLab e entre na aba de produtos (catálogo).
2. Clique em "Excluir" em um produto com movimentações.
3. Confira nome, SKU, o aviso de que não pode ser desfeito e a contagem de
   movimentações.
4. Clique em "Cancelar": o produto deve continuar na lista.
5. Abra de novo e pressione Esc: o produto deve continuar na lista.
6. Abra de novo e clique em "Excluir produto": o produto some e aparece
   "Produto <nome> excluído."
7. Abra a aba de movimentações: o histórico do produto excluído continua lá.
8. Cadastre um produto novo, exclua-o e confira a mensagem de que não há
   movimentações.

### Resultados

Verificado no Chromium com Playwright: cancelar e Esc mantêm o produto;
confirmar remove o produto; o histórico é mantido; nenhum erro na página.

## 2. Busca sem diferenciar maiúsculas e acentos

### Problema (Alta prioridade)

A busca comparava o texto exatamente como digitado. Procurar "cafe" não achava
"Café", e "mouse" não achava "Mouse sem fio Pro" quando a caixa das letras
diferia.

### O que mudou

- A consulta, o nome e o SKU do produto passam por uma normalização antes da
  comparação: decomposição NFD, remoção dos acentos, minúsculas (`pt-BR`) e
  remoção de espaços nas pontas.
- Exemplos: "mouse" e "MOUSE" acham "Mouse sem fio Pro"; "ace-202" acha
  ACE-202; "cafe" acha "Café".
- A exportação CSV também respeita a busca, pois usa a mesma função.

### Como foi feito

| Arquivo | Alteração |
|---------|-----------|
| `app.js` | nova função `normalizeSearch`, aplicada em `filtered` à consulta, ao nome e ao SKU |

### Roteiro de teste

1. Na lista de produtos, digite `mouse` na busca: "Mouse sem fio Pro" aparece.
2. Digite `MOUSE`: o resultado é o mesmo.
3. Digite `ace-202`: o produto de SKU ACE-202 aparece.
4. Renomeie um produto para "Café especial" e digite `cafe`: ele é encontrado.
5. Digite um texto com espaços nas pontas, como ` mouse `: o resultado é o mesmo.
6. Com a busca preenchida, clique em "Exportar CSV" e confira que o arquivo
   contém só os produtos filtrados.

### Resultados

Verificado no Chromium com Playwright: todos os casos acima passaram, sem erros
na página.

## Ajuste menor

O rótulo de versão agora mostra **1.5.2** na tela inicial e na aba "Sobre o
sistema" (também atualizado em `package.json` e `package-lock.json`).

## Melhorias da revisão não implementadas nesta branch

- Testes automatizados das regras de estoque.
- Guardar o ID do produto nas movimentações (hoje elas usam o nome).
- Guardar o estoque no servidor (hoje fica no armazenamento local do navegador).

## Diagrama de casos de uso

Os casos de uso novos ou alterados na versão 1.5.2 aparecem em amarelo.
O Administrador herda tudo o que o Funcionário faz.

![Diagrama de casos de uso do StockLab](diagramas/casos-de-uso.png)

Versão vetorial: [casos-de-uso.svg](diagramas/casos-de-uso.svg). Fonte
PlantUML: [casos-de-uso.puml](diagramas/casos-de-uso.puml).

Versão em Mermaid (o Mermaid não tem diagrama de casos de uso nativo, então
usamos um fluxograma):

```mermaid
flowchart LR
  Cliente([Cliente])
  Funcionario([Funcionário])
  Administrador([Administrador])
  Administrador -- "generaliza" --> Funcionario

  subgraph StockLab
    UC1(["Entrar no sistema"])
    UC2(["Gerenciar Minha conta<br/>alterar nome/foto, trocar senha"])
    UC3(["Consultar painel"])
    UC4(["Buscar produtos<br/>«1.5.2»"])
    UC5(["Filtrar por categoria/preço"])
    UC6(["Cadastrar/editar produto"])
    UC7(["Excluir produto<br/>«1.5.2»"])
    UC8(["Confirmar exclusão<br/>«1.5.2 novo»"])
    UC9(["Registrar movimentação"])
    UC10(["Gerenciar pedidos"])
    UC11(["Exportar CSV"])
    UC12(["Listar contas"])
  end

  Cliente --- UC1
  Cliente --- UC2
  Funcionario --- UC1
  Funcionario --- UC2
  Funcionario --- UC3
  Funcionario --- UC4
  Funcionario --- UC5
  Funcionario --- UC6
  Funcionario --- UC7
  Funcionario --- UC9
  Funcionario --- UC10
  Funcionario --- UC11
  Administrador --- UC12
  UC7 -. "«include»" .-> UC8

  classDef novo fill:#fff3bf,stroke:#e67700,stroke-width:2px;
  class UC4,UC7,UC8 novo;
```
