# Mason - Correção de Erro LSP no Neovim

```text
Erro LSP:

/opt/nvim/share/nvim/runtime/lua/vim/lsp/_transport.lua:68: Spawning language server with cmd: `{ "vscode-html-language-server", "--stdio" }` failed. The language server is either not installed, missing from PATH, or not executable.
Press ENTER or type command to continue
```



O erro ocorre porque o Neovim tenta inicializar o Language Server de HTML (`vscode-html-language-server`) configurado manualmente no final do bloco LSP, mas o binário não está instalado no seu sistema nem foi adicionado ao seu `PATH`.   

No seu `init.vim`, você força a ativação manual com:

Vim Script

```lisp
vim.lsp.config.html = { on_attach = on_lsp }
pcall(function() vim.lsp.enable("html") end)
```

Como o `mason` e o `mason-lspconfig` já estão presentes na sua lista de plugins, você pode resolver isso instalando o binário via Mason ou gerenciando-o automaticamente.

### Solução 1: Instalar o servidor via Mason (Recomendado)

O pacote oficial do VS Code HTML Language Server pode ser instalado diretamente de dentro do Neovim:

1. Abra o Neovim:

   Bash

   ```bash
   nvim
   ```

2. Abra a interface do Mason digitando o comando:

   Vim Script

   ```lisp
   :Mason
   ```

3. Digite `/` para buscar, digite `html-lsp` (ou navegue até a categoria **LSP**) e pressione `i` em cima de `html-lsp` (que fornece o `vscode-html-language-server`).

4. Aguarde a instalação concluir e feche o menu pressionando `q`.

> *Nota:* O Mason precisa do `npm` e `Node.js` disponíveis na máquina para compilar/baixar os servidores baseados no VS Code.

### Solução 2: Delegar o gerenciamento ao Mason no `init.vim`

Em vez de inicializar o `html` e `cssls` manualmente fora da lista, adicione-os na chave `ensure_installed` do `mason-lspconfig`. Dessa forma, o próprio Mason se encarrega de baixá-los e colocá-los no `PATH` do Neovim:

Substitua o trecho final da seção `--- MASON + LSP ---` no seu `init.vim`:

Lua

```lua
	if ok_lspconfig then
		mason_lspconfig.setup({
			ensure_installed = { "ts_ls", "lua_ls", "ruff", "html", "cssls" },
			automatic_installation = true,
			handlers = {
				function(server_name)
					vim.lsp.config[server_name] = { on_attach = on_lsp }
					vim.lsp.enable(server_name)
				end,
			},
		})
	end
```

E remova estas 4 linhas manuais que ficam logo abaixo:

Lua

```lua
	-- REMOVA OU COMENTE ESSAS LINHAS:
	-- vim.lsp.config.html = { on_attach = on_lsp }
	-- vim.lsp.config.cssls = { on_attach = on_lsp }
	-- pcall(function() vim.lsp.enable("html") end)
	-- pcall(function() vim.lsp.enable("cssls") end)
```

### Solução 3: Instalar globalmente no Debian via npm

Se preferir manter o binário acessível globalmente no terminal Debian:

Bash

```bash
sudo npm install -g vscode-langservers-extracted
```

*Verificação:* No terminal, rode `which vscode-html-language-server`. O retorno deve apontar para o caminho do executável (ex.: `/usr/bin/vscode-html-language-server` ou no diretório do seu versionador/npm).