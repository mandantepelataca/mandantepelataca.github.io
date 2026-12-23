# Como colocar o Mandante no ar (GitHub Pages, grátis)

Endereço final: **https://mandantepelataca.github.io**

## 1. Criar o espaço "mandantepelataca" no GitHub (uns 3 minutos)

Para o endereço ser exatamente `mandantepelataca.github.io`, o site precisa morar numa organização (ou conta) com esse nome.

1. Entre em https://github.com com a sua conta.
2. Toque na sua foto › **Your organizations** › **New organization** › plano **Free**.
3. Nome da organização: `mandantepelataca`. Toque em **Next** e conclua.
4. Dentro da organização, toque em **New repository**:
   - Nome: `mandantepelataca.github.io` (exatamente assim)
   - **Public**
   - Toque em **Create repository**.

## 2. Colocar os arquivos

**Opção A: o Claude envia por você (recomendado).**
Dê acesso do Claude ao repositório novo (em claude.ai, nas configurações de conectores do GitHub, inclua a organização `mandantepelataca`). Depois é só avisar na conversa que o Claude envia os arquivos e liga o site.

**Opção B: manual.**
Na página do repositório, toque em **uploading an existing file**, arraste **o conteúdo** da pasta do zip (index.html, sw.js, manifest.webmanifest, og-image.png, .nojekyll e a pasta icons) e toque em **Commit changes**.

## 3. Ligar o site

Em **Settings › Pages**: *Source* = **Deploy from a branch**, *Branch* = **main** e **/ (root)**, **Save**.
Em 1 ou 2 minutos o jogo fica no ar em https://mandantepelataca.github.io

## Como as pessoas instalam no celular

- **Android (Chrome):** a tela inicial do jogo mostra o botão **Instalar no celular**. Também dá pelo menu ⋮ › *Instalar app*.
- **iPhone (Safari):** a tela inicial mostra o passo a passo: **Compartilhar** › **Adicionar à Tela de Início**.

O app tem ícone próprio, abre em tela cheia, funciona sem internet e se atualiza sozinho quando uma versão nova é publicada.

## Bom saber

- As carreiras ficam salvas no aparelho. O **código de salvamento** leva o progresso para outro celular.
- O estádio 3D precisa de internet na primeira vez que for aberto; depois fica guardado.
