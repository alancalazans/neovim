# Plug.vim - Onde colocar para o Neovim-QT

No Ubuntu, para o `neovim-qt`, você deve colocar o arquivo `plug.vim` no diretório de dados do Neovim, e não em um diretório específico do `neovim-qt`.

O caminho padrão recomendado oficialmente é:

**`~/.local/share/nvim/site/autoload/plug.vim`**

### 📝 Instalação e configuração

Para garantir que o diretório seja criado corretamente, recomenda-se usar o comando oficial de instalação com um clique (execute no terminal):

```bash
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
```

Após a execução, o arquivo será automaticamente baixado para o local correto.

### 💡 Notas complementares

- **Princípio**: O `neovim-qt` é apenas uma interface gráfica (GUI) do Neovim, compartilhando o mesmo mecanismo de plugins e configurações do Neovim (como `init.vim` ou `init.lua`). Portanto, a localização do `plug.vim` segue as regras do Neovim.
- **Diretório de plugins**: Os plugins gerenciados pelo `vim-plug` serão instalados por padrão em `~/.local/share/nvim/plugged/` (ou em um caminho especificado por você na função `plug#begin()` dentro do `init.vim`).
- **Se você usa uma configuração antiga**: Se o seu arquivo de configuração estiver em `~/.config/nvim/init.vim` e você não conseguir carregar o `plug.vim` através do caminho padrão, você também pode tentar criar manualmente o diretório `~/.config/nvim/autoload/` e colocar o arquivo dentro dele (este é um caminho alternativo comum em algumas versões ou configurações específicas).