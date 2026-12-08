<div align="center">

<img src="docs/imagens/banner.png" alt="Jak II em português do Brasil" width="100%">

# Jak II — Tradução PT-BR

**Tradução para português do Brasil do Jak II de PlayStation 2 (versão americana).**

[![Baixar o patch](https://img.shields.io/github/v/release/LamarcKz/jak2-traducao-ptbr?include_prereleases&label=baixar%20o%20patch&style=for-the-badge&color=F97316)](https://github.com/LamarcKz/jak2-traducao-ptbr/releases/latest)
![Plataforma](https://img.shields.io/badge/PlayStation%202-USA-1f6feb?style=for-the-badge)
![Idioma](https://img.shields.io/badge/idioma-PT--BR-009c3b?style=for-the-badge)
[![Downloads](https://img.shields.io/github/downloads/LamarcKz/jak2-traducao-ptbr/total?style=for-the-badge&color=B91C1C&label=downloads)](https://github.com/LamarcKz/jak2-traducao-ptbr/releases)

[Baixar](#-baixar) · [Como aplicar](#-como-aplicar) · [Como jogar](#-como-jogar) · [Limitações](#-limitações-conhecidas) · [Dúvidas](#-dúvidas-frequentes)

</div>

---

## 🎮 O que vem traduzido

- **Português no menu de legendas**, com a bandeira do Brasil. Nenhum idioma original sai do jogo.
- **Menus, missões e dicas** em português.
- **Legendas das cenas**: as 1.404 falas diferentes do jogo.
- **Letras acentuadas desenhadas na fonte do jogo**: á é í ó ú â ê ô ã õ à, ç e º, também nas maiúsculas.
- **As vozes continuam em inglês** (ou no idioma escolhido em *Language*). Só os textos mudam.

## 📸 Fotos

| | |
|:---:|:---:|
| <img src="docs/imagens/01-idioma.png" width="420"><br>Português no menu de legendas | <img src="docs/imagens/02-opcoes.png" width="420"><br>Menus com acentos |
| <img src="docs/imagens/03-salvar.png" width="420"><br>Tela de salvar | <img src="docs/imagens/04-legenda-samos.png" width="420"><br>Legendas das cenas |
| <img src="docs/imagens/05-legenda-jak.png" width="420"><br>Falas dos personagens | <img src="docs/imagens/06-legenda-keira.png" width="420"><br>Diálogos traduzidos |

## 📥 Baixar

Baixe o arquivo **`Jak II (USA) PT-BR v1.0.xdelta`** na página de **[versões (Releases)](https://github.com/LamarcKz/jak2-traducao-ptbr/releases/latest)**.

> [!IMPORTANT]
> O patch **não contém o jogo**. Você precisa da sua própria cópia do Jak II americano, em ISO, feita a partir do seu disco.

## 💿 Qual ISO usar

O patch só funciona nesta versão exata:

| | |
|---|---|
| **Jogo** | Jak II (USA) (En,Ja,Fr,De,Es,It,Ko) (v1.00) |
| **Código** | SCUS-97265 |
| **Tamanho** | 4.410.671.104 bytes |
| **CRC32** | `8F208AA3` |
| **MD5** | `2544e1a72a4769ea707244e0c7a9a072` |
| **SHA-1** | `6fbe90e0b1317cdba8c19220939f9d4cc2328ea2` |

Para conferir o MD5 no Windows, abra o PowerShell na pasta da ISO e rode:

```powershell
Get-FileHash "Jak II (USA) (En,Ja,Fr,De,Es,It,Ko) (v1.00).iso" -Algorithm MD5
```

Versão europeia (PAL), *Greatest Hits* ou ISO modificada não servem.

## 🛠️ Como aplicar

### Jeito fácil: Delta Patcher (Windows)

1. Baixe o **[Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases)** e abra o programa.
2. Em **Original file**, escolha a ISO do Jak II americano.
3. Em **XDelta patch**, escolha o `Jak II (USA) PT-BR v1.0.xdelta`.
4. Clique em **Apply patch**.

> [!TIP]
> Faça uma cópia da ISO antes. O Delta Patcher grava a tradução por cima do arquivo escolhido.

### Pela linha de comando (xdelta3)

```
xdelta3 -d -s "Jak II (USA) (En,Ja,Fr,De,Es,It,Ko) (v1.00).iso" "Jak II (USA) PT-BR v1.0.xdelta" "Jak II (USA) PT-BR.iso"
```

A ISO traduzida tem o mesmo tamanho da original e este MD5: `9a2e73320a9f582dae232f6cb048fe74`.

## ▶️ Como jogar

1. Abra a ISO traduzida no **[PCSX2](https://pcsx2.net/)** (ou grave num disco para PS2 desbloqueado).
2. No jogo, entre em **Options → Game Options → Subtitle Language** e escolha **Português** (a bandeira do Brasil).
3. Pronto: menus, missões e legendas aparecem em português.

> [!NOTE]
> **RetroAchievements funciona.** O executável do jogo não é alterado, então o hash do RetroAchievements continua o mesmo da ISO original e as conquistas valem normalmente.

## ⚠️ Limitações conhecidas

- Algumas palavras desenhadas como imagem continuam em inglês: o HUD das corridas (*LAP*, *TIME*, *1st/2nd*), o *MISS* do minijogo do Hip Hog, um cartão de título da abertura e placas do cenário.
- A tela de aviso legal do começo fica como no original.
- Se você escolher outro idioma de legenda, os menus também passam para esse idioma.

## ❓ Dúvidas frequentes

<details>
<summary><b>O Delta Patcher deu erro de checksum. E agora?</b></summary>

A sua ISO não é a versão exata que o patch espera. Confira o MD5 na seção [Qual ISO usar](#-qual-iso-usar).
</details>

<details>
<summary><b>As vozes ficam em português?</b></summary>

Não. O jogo nunca teve dublagem em português. A tradução cobre os textos e as legendas.
</details>

<details>
<summary><b>Funciona no PS2 de verdade?</b></summary>

A ISO traduzida tem a mesma estrutura do disco original, então deve rodar onde a ISO original roda. Os testes foram feitos no PCSX2.
</details>

<details>
<summary><b>Encontrei um erro de tradução.</b></summary>

Abra uma [issue](https://github.com/LamarcKz/jak2-traducao-ptbr/issues) com uma foto da tela e o texto certo.
</details>

## 📝 Versões

Veja o [CHANGELOG](CHANGELOG.md).

## 👤 Créditos

Tradução, fonte acentuada e ferramentas por **[LamarcKz](https://github.com/LamarcKz)**.

## ⚖️ Aviso legal

Projeto de fã, sem fins lucrativos e sem ligação com a Naughty Dog ou a Sony Interactive Entertainment. Jak II é marca registrada da Sony Interactive Entertainment. Este repositório distribui apenas um patch com as diferenças da tradução: **nenhum arquivo do jogo é distribuído**. Use o patch só com uma cópia do jogo que você possui.
