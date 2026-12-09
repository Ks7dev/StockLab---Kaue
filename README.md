# StockLab 1.5.2

O StockLab é uma demonstração de controle de estoque para pequenos comércios, feita para atividades de projeto de software. Ele cadastra produtos, registra entradas e saídas, acompanha pedidos e destaca itens abaixo do estoque mínimo. As contas e as sessões ficam em um banco SQLite no servidor. Produtos, movimentações e pedidos ficam no armazenamento local (`localStorage`) do navegador.

A versão **1.5.2** acrescenta a confirmação antes de excluir produtos e uma busca que ignora maiúsculas e acentos.

## O que muda na versão 1.5.2

1. **Confirmação antes de excluir produto.** O botão *Excluir* do catálogo abre uma janela com o nome e o SKU do produto, o aviso de que a ação não pode ser desfeita e a quantidade de movimentações dele. O histórico de movimentações é mantido. *Cancelar* (foco inicial) e a tecla `Esc` mantêm o produto. Depois de confirmar, aparece "Produto <nome> excluído."
2. **Busca sem diferenciar maiúsculas, minúsculas e acentos**, no nome e no SKU. Exemplos: `mouse` e `MOUSE` encontram "Mouse sem fio Pro"; `ace-202` encontra ACE-202; `cafe` encontra "Café". A exportação CSV usa o mesmo filtro.
3. **Rótulo de versão 1.5.2** na tela inicial e na aba *Sobre o sistema*.

Detalhes, roteiros de teste e itens pendentes: [doc/MELHORIAS.md](doc/MELHORIAS.md).
Histórico completo de versões: [CHANGELOG.md](CHANGELOG.md).

![Diagrama de casos de uso do StockLab](doc/diagramas/casos-de-uso.png)

## Requisitos

- Node.js 22.13 ou mais recente (o SQLite nativo vem com o Node).
- Um navegador atual, como Chrome ou Edge.
- Nenhuma dependência npm.

## Instalação e execução

1. Clone o repositório:

   ```bash
   git clone https://github.com/Ks7dev/StockLab---Kaue.git
   ```

2. Entre na pasta do projeto:

   ```bash
   cd StockLab---Kaue
   ```

3. Confira a versão do Node.js (precisa ser 22.13 ou mais recente):

   ```bash
   node --version
   ```

4. Não é necessário rodar `npm install`.
5. Crie uma conta de demonstração de cada perfil. O comando mostra o e-mail e uma senha inicial diferente para cada conta; guarde as senhas em local privado:

   ```bash
   npm run contas:demo
   ```

6. Inicie o servidor:

   ```bash
   npm start
   ```

7. Abra <http://localhost:3000> no navegador e entre com uma das contas do passo 5.

O servidor escuta em `127.0.0.1:3000` por padrão. Variáveis de ambiente opcionais:

| Variável | Para que serve |
|----------|----------------|
| `PORT` | porta do servidor (padrão `3000`) |
| `STOCKLAB_HOST` | endereço de escuta (padrão `127.0.0.1`) |
| `STOCKLAB_ORIGIN` | endereço público de uma instalação com HTTPS; habilita cookies `Secure` e a validação da origem das requisições |
| `STOCKLAB_DB` | caminho do arquivo SQLite (padrão `.stocklab/contas.sqlite`) |

### Criar uma conta avulsa

Perfis aceitos: `cliente`, `funcionario` e `administrador`.

```bash
npm run conta -- email@exemplo.com cliente "Nome"
```

### Rodar os testes

```bash
npm test
```

## Manual de uso

### Perfis

| Perfil | Ao entrar | O que pode fazer |
|--------|-----------|------------------|
| Cliente | abre **Minha conta** | editar os próprios dados; não acessa o estoque |
| Funcionário | abre o sistema de estoque | usar o estoque e editar a própria conta |
| Administrador | abre o sistema de estoque | tudo do Funcionário e ver a lista de contas em Minha conta |

### Entrar

1. Abra <http://localhost:3000>. Sem sessão ativa, você é levado à tela de login.
2. Informe o e-mail e a senha da conta e clique em **Entrar**.
3. Após muitas tentativas seguidas, o servidor pede para aguardar antes de tentar de novo.

### Visão geral

1. No menu lateral, clique em **Visão geral**.
2. Confira as métricas: produtos cadastrados, unidades em estoque, valor em estoque e produtos com alerta.
3. Veja **Estoque em atenção**: produtos zerados ou abaixo do estoque mínimo.
4. Veja **Últimas movimentações** (as quatro mais recentes) e use **Ver todas** para abrir a aba de movimentações.
5. Mais abaixo fica o painel de **Pedidos** (veja a seção Pedidos).

### Produtos

1. Abra **Produtos** no menu lateral.
2. **Novo produto:** clique em **＋ Novo produto**, preencha nome, SKU, categoria, preço, quantidade e estoque mínimo e clique em **Salvar produto**. O SKU precisa ser único, sem diferenciar maiúsculas; um SKU repetido é recusado.
3. **Editar:** clique em **Editar** na linha do produto, altere os campos e salve.
4. **Buscar:** digite no campo de busca; o nome e o SKU são comparados sem diferenciar maiúsculas e acentos.
5. **Filtrar e ordenar:** escolha uma categoria, informe preço mínimo e/ou máximo (o mínimo não pode passar do máximo) e, se quiser, ordene por menor ou maior preço.
6. **Exportar CSV:** clique em **⇩ Exportar CSV**. O arquivo `stocklab-produtos.csv` traz os produtos exibidos pelo filtro atual. O botão fica desabilitado enquanto os filtros de preço forem inválidos.
7. **Excluir:** clique em **Excluir**, confira o nome, o SKU e a contagem de movimentações e clique em **Excluir produto**. Para desistir, use **Cancelar**, o **✕** ou `Esc`.

### Movimentações

1. Abra **Movimentações** para ver o histórico (do mais recente para o mais antigo).
2. Clique em **＋ Registrar movimentação**.
3. Escolha o produto, o tipo (entrada ou saída) e a quantidade.
4. Informe o **responsável** (obrigatório). A observação é opcional.
5. Clique em **Registrar movimentação**. Uma saída maior que o saldo disponível é bloqueada com o aviso "A quantidade solicitada supera o estoque disponível."

### Pedidos

Os pedidos ficam na aba **Visão geral**, no painel **Pedidos**.

1. Clique em **＋ Novo pedido**.
2. Informe a identificação (por exemplo, "Pedido 388") e a situação: Aberto, Em andamento, Concluído ou Cancelado.
3. Clique em **Salvar pedido**. Para mudar um pedido, use **Editar** na linha.
4. O painel mostra quantos pedidos estão abertos e quantos estão em andamento.

### Minha conta

1. Clique em **Minha conta** no topo da tela (clientes já entram nela).
2. **Nome:** altere o campo e clique em **Salvar perfil**. O e-mail é somente leitura.
3. **Foto:** escolha uma imagem JPG, PNG ou WebP de até 512 KB e salve. Use **Remover foto** para tirá-la.
4. **Senha:** informe a senha atual, a nova senha (de 12 a 128 caracteres, diferente da atual) e a confirmação, e clique em **Alterar senha**. A troca encerra as sessões da conta e pede um novo login.
5. **Administrador:** a seção **Contas cadastradas** lista nome, e-mail e perfil de todas as contas.
6. Funcionários e administradores voltam ao estoque por **Voltar ao estoque**.

### Restaurar dados

1. No topo da página de estoque, clique em **↻ Restaurar dados**.
2. Confirme a mensagem do navegador. Os produtos e as movimentações voltam aos dados iniciais, a lista de pedidos fica vazia e os filtros são limpos. As alterações feitas naquele navegador são perdidas.

### Sair

1. Clique em **Sair** no topo da tela (estoque ou Minha conta).

## Dados e armazenamento

- **Contas e sessões:** SQLite em `.stocklab/contas.sqlite` (ou no caminho de `STOCKLAB_DB`). A pasta `.stocklab/` é ignorada pelo Git.
- **Produtos, movimentações e pedidos:** `localStorage` do navegador, na chave `stocklab.demo.v14`. Esses dados pertencem à origem aberta (protocolo, endereço e porta). Se você abrir o sistema em outra porta ou endereço, verá outros dados; os da origem anterior continuam lá.
- O estoque não é compartilhado entre navegadores nem entre usuários.

## Estrutura do projeto

```text
.
├── index.html, app.js, styles.css   estoque (produtos, movimentações, pedidos)
├── entrar.html                      login
├── conta.html                       Minha conta
├── acesso.js, acesso.css            lógica e estilo das telas de acesso
├── server.js                        servidor HTTP e API de contas
├── lib/                             banco de contas (SQLite) e regras de conta
├── scripts/conta.js                 criação de contas pela linha de comando
├── test/                            testes (npm test)
├── doc/                             MELHORIAS.md e diagramas de casos de uso
└── LEIA-ME.txt                      guia rápido em texto simples
```

## Limitações conhecidas

- Faltam, nesta versão, três melhorias da revisão de código: testes automatizados das regras de estoque, guardar o ID do produto nas movimentações (hoje elas guardam o nome) e guardar o estoque no servidor (hoje fica no navegador).
- Os pedidos têm apenas identificação, data e situação; não há produtos associados e eles não alteram o estoque.
- A exportação CSV traz código, nome, categoria, preço e estoque, sem o estoque mínimo.
- Não há opção de excluir pedidos.
