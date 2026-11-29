# Configurando fontes no Neovim

> **Obs.:** O Neovim roda diretamente no terminal, o que significa que ele próprio não gerencia nem renderiza fontes — a renderização e a escolha tipográfica ficam a cargo de uma interface gráfica dedicada (**Neovim GUI**, como Neovim-QT).

### Se você usa uma GUI dedicada (ex: Neovim-QT)

Em interfaces gráficas que suportam a opção de fonte nativa do Neovim, você pode consultar a fonte ativa e listar as fontes instaladas no sistema operacional:

1. **Verificar a fonte atual no Neovim:**
```vim
:set guifont?
```


2. **Listar as fontes instaladas no sistema:**
* **Linux / macOS:** Abra um terminal ou execute direto do Neovim:
```vim
:!fc-list : family | sort -u
```


Para filtrar apenas fontes monoespaçadas (recomendadas para código):
```vim
:!fc-list :spacing=mono family | sort -u
```


* **Windows (PowerShell):**
```powershell
[System.Drawing.FontFamily]::Families | Select-Object Name
```




3. **Alterar a fonte na GUI:**
No seu arquivo de configuração (`init.lua`):
```lua
vim.o.guifont = "NomeDaFonte:h12"
```



> **Obs.:** 
>
> Se você usa o Neovim no Terminal.
>
> Quando executado dentro de um terminal padrão, a diretiva `guifont` não surte efeito. O Neovim herda automaticamente a fonte configurada no emulador portanto configure as fontes no Neovim-QT.


