# Neovim e Neovim-QT - Instalar no Debian

**1. Abra o Terminal e entre na pasta Downloads**

```shell
cd ~/Downloads
```

**2. Baixe o Neovim compactado extraia e mova para `/opt/nvim`, crie um link do executável em `/usr/local/bin`**

```shell
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
tar -zxvf nvim-linux-x86_64.tar.gz
sudo mv nvim-linux-x86_64 /opt/nvim
ln -sf /opt/nvim/bin/nvim /usr/local/bin/
```

**3. Instalando o Neovim-QT**

```shell
sudo apt update
sudo apt install neovim-qt
```

**4. Abra o Neovim uma vez para seja criado o caminho `~/.local/share/nim`**

```shell
nvim
# Para sair tecle <:>, digite `q` e tecle <ENTER>
```

**5. Baixe o arquivo de configuração `init.vim` do Neovim**

```shell
curl -LO https://raw.githubusercontent.com/alancalazans/neovim/master/init.vim
# Crie a pasta:
mkdir -p ~/.config/nvim
# Mova `init.vim` para:
mv init.vim ~/.config/nvim/
```

**6. Baixe o `plug.vim` (instalador de pacotes) no diretório padrão do usuário**
A maneira mais segura é instalar o vim-plug no diretório de dados do usuário. Execute este comando no terminal (este é o método oficial recomendado ):

```bash
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
```
> **Nota:** Isso baixará o `plug.vim` para `~/.local/share/nvim/site/autoload/`.

**7. Abra o Neovim mais uma vez e instale os pacotes**

```shell
nvim
# Para instalar os pacotes tecle <:>, digite `PlugInstall` e tecle <ENTER>
# Quando finalizar a instalação dos pacotes para sair:
# Tecle <:>, digite `qall` e tecle <ENTER>
```

**8. Para configurar servidor LSP de linguagem (é necessário ter o Node previamente instalado no sistema)**

```shell
# Abra o Neovim
nvim
# Tecle <:>, digite `Mason`, tecle <ENTER>, tecle </>, escreva `html-lsp`, tecle <ENTER>, ao localizar tecle
# <ENTER> e <i> o pacote `html-lsp será instalado e para sair do editor:
# Tecle <:>, digite `qall` e tecle <ENTER>
```

**9. Sobre a fonte no editor Neovim-QT**

```shell
# Abra o Neovim
nvim
# Para verificar a fonte em uso:
# Tecle <:>, digite `set guifont?`, tecle <ENTER>
# Para mudar a fonte (uma fonte que esteja presente no sistema):
# Tecle <:>, digite `set guifont=MonoLisa:h11`, tecle <ENTER>
# Obs.: (`MonoLisa` é nome da fonte e `h11` é o tamanho da mesma a ser usado) 
```

