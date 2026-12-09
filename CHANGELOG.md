# Changelog

Todas as mudanças relevantes do StockLab ficam registradas aqui.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões seguem o [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [1.5.2] - 2026-12-09

Melhorias de alta prioridade da revisão da versão 1.5.1. Detalhes e roteiros de teste em [doc/MELHORIAS.md](doc/MELHORIAS.md).

### Adicionado
- Confirmação antes de excluir um produto. A janela mostra o nome e o SKU, avisa que a ação não pode ser desfeita e informa quantas movimentações o produto tem. Cancelar, ✕ ou `Esc` mantêm o produto.
- `README.md` com as novidades da versão, a instalação e o manual de uso atualizado.
- `CHANGELOG.md` (este arquivo).
- Pasta `doc/` com `MELHORIAS.md` e o diagrama de casos de uso (`doc/diagramas/casos-de-uso.puml`, `.svg` e `.png`).

### Alterado
- A busca do catálogo ignora maiúsculas, minúsculas e acentos no nome e no SKU. Por exemplo, `mouse` encontra "Mouse sem fio Pro", `ace-202` encontra ACE-202 e `cafe` encontra "Café". A exportação CSV usa o mesmo filtro.
- Depois da exclusão, a mensagem passa a citar o nome do produto: "Produto <nome> excluído."
- O `LEIA-ME.txt` ganhou a seção "Novidades da versão 1.5.2" com o teste manual.

### Corrigido
- A tela inicial e a aba "Sobre o sistema" mostravam "Versão 1.5". Agora mostram a versão entregue, 1.5.2, a mesma do `package.json`.

## [1.5.1] - 2026-12-01

### Adicionado
- Login com três perfis: cliente, funcionário e administrador. As permissões são conferidas no servidor. O cliente vai para Minha conta e recebe erro 403 ao tentar abrir o estoque. Só o administrador vê a lista de contas.
- Tela Minha conta: alterar o nome, trocar ou remover a foto e trocar a senha. A troca pede a senha atual e encerra as sessões da conta.
- Servidor Node.js (`server.js`) com contas e sessões no SQLite nativo do Node 22.13, sem dependências npm.
- O cookie de sessão é `HttpOnly` e `SameSite=Lax`, e o servidor valida a origem das requisições.
- Os comandos `npm run contas:demo` e `npm run conta` criam contas com senha inicial aleatória.
- Testes automatizados (`npm test`) dos fluxos de sessão, permissões e conta.

### Corrigido
- O servidor inicia em `127.0.0.1:3000` mesmo quando a variável `HOST` já está definida no terminal. Para trocar o endereço ou a porta, use `STOCKLAB_HOST` e `PORT`.

## [1.5] - 2026-11-27

As seis demandas da versão 1.5.

### Adicionado
- Estoque mínimo por produto, com alerta de reposição no painel.
- SKU único no cadastro e na edição. A comparação ignora maiúsculas e espaços nas pontas, e o aviso aparece junto ao campo.
- Filtro e ordenação por preço, com validação da faixa: o mínimo deve ser menor ou igual ao máximo.
- Painel de pedidos com identificação e situação: aberto, em andamento, concluído ou cancelado.
- Responsável obrigatório nas movimentações. As movimentações antigas aparecem como "Não informado".

### Corrigido
- O valor total do estoque mostrava R$ 4.382,10, que era só a soma dos preços unitários. Agora multiplica o preço pela quantidade de cada produto e soma em centavos. Na base inicial, o total é R$ 25.072,00.

## [1.4] - 2026-11-26

### Adicionado
- Versão inicial recebida para continuidade do projeto: catálogo de produtos, movimentações de entrada e saída, painel de visão geral e exportação CSV, com os dados guardados no navegador.

[1.5.2]: https://github.com/Ks7dev/StockLab---Kaue/compare/07b6c52...Melhorias
[1.5.1]: https://github.com/Ks7dev/StockLab---Kaue/compare/0286d0f...07b6c52
[1.5]: https://github.com/Ks7dev/StockLab---Kaue/compare/d0533cb...0286d0f
[1.4]: https://github.com/Ks7dev/StockLab---Kaue/commit/d0533cb
