# Tradução PT-BR Call of Duty: Modern Warfare 3 (2011)

Tradução completa da **Campanha** e **Special Ops** com todas as DLCs para *Call of Duty: Modern Warfare 3 (2011)*.

---

## Sobre

- **Autor:** JasonBrody47 (Luan Eduardo)
- **Arquitetura:** Compatível com 32 e 64 bits
- **Versões:** Steam e Non-Steam
- **Instalação:** Não substitui nenhum arquivo do jogo

---

| Menu Principal | Campanha | SpecOps | Cutscene | In-game |
| :---: | :---: | :---: | :---: | :---: |
| ![Menu Principal](pictures/menu_principal.png)| ![Menu Campanha](pictures/menu_campanha.png) | ![SpecOps](pictures/menu_specops.png) | ![Cutscene](pictures/cutscene.png) | ![In-game](pictures/terca_feira_negra.png) |

---

## Builds Testadas e Validadas

| Plataforma | Arquitetura | Build ID | SHA256 |
|------------|-------------|----------|--------|
| Steam | 64 bits | 24615914 (v2.0.15) | `A97D2BBC7E495E4CF1A3B7E9A021E25B2C7B461D63F2B88D3CFE8782E8DC1023` |
| Steam | 32 bits | 714198 (v1.9.461) | `EA284F38619FD9B94C5ED5B9184E5C76175E4F56708B04021603F7EDB00E9A85` |
| MULTI6-PLAZA (ISO) | 32 bits | v1.9.461 | `A97D2BBC7E495E4CF1A3B7E9A021E25B2C7B461D63F2B88D3CFE8782E8DC1023` |

---

## Observações Importantes

- **Não substitui nenhum arquivo do jogo** — instalação limpa e reversível
- **Compatível com 32 e 64 bits**
- **Funciona nas versões Steam e Non-Steam**

---

## Como Instalar

### 1. Identifique sua versão do jogo
Abra o **Gerenciador de Tarefas** → aba **Detalhes** → procure por `iw5sp.exe` e verifique se é **32 bits** ou **64 bits**.

### 2. Copie os arquivos correspondentes
- [Baixe aqui](https://github.com/LuanEduardo47/traducao-mw3/releases/latest/download/traducao_mw3.zip) a versão mais recente do **`traducao_mw3.zip`**
- Abra o zip e vá na pasta **`64_bits`** (se 64 bits) ou **`32_bits`** (se 32 bits)
- Copie ou arraste **todo o conteúdo** para a **pasta raiz do jogo** (Nenhum arquivo será substituído)

### 3. (Opcional) Instalar interface HD
- [Baixe aqui](https://github.com/LuanEduardo47/traducao-mw3/releases/latest/download/interface_hd.zip) a versão mais recente do **`interface_hd.zip`**
- Abra o zip e vá na pasta **`interface_hd`**
- Copie ou arraste **todo o contéudo** para a **pasta raiz do jogo** (Nenhum arquivo será substituído)

---

## Interface HD (Opcional)

Esta tradução acompanha uma interface com fontes e ícones em HD opcional para 1080p+.
Como o jogo foi projetado para 720p, a fonte e ícones ficam horríveis em telas 1080p+.
Para a qualidade correta, deixe a opção QUALIDADE DA IMAGEM em VÍDEO AVANÇADO como "Nativo".
Upscale feito com a ferramenta [Texture Upscaler](https://github.com/unamed666/TextureUpscaler).
 Todas as texturas foram revisadas manualmente e várias tiveram de ser refeitas do zero a mão.


## Compatibilidade com ReShade

Tanto a tradução quanto o ReShade usam a `d3d9.dll` como proxy, mas **podem funcionar juntos**:

1. Renomeie a d3d9.dll da tradução, por exemplo: d3d9_traducao.dll
2. Instale o ReShade normalmente
3. Edite a sessão [PROXY] no ReShade.ini para:
```ini
[PROXY]
EnableProxyLibrary=1
ProxyLibrary=d3d9_traducao.dll  ; ou o nome que você escolheu
```

---

## Estrutura de Pastas
- traducao_mw3.zip
```
├── 32_bits/                    # Arquivos para versão 32 bits
│   ├── zone/
│       ├── english/
│       │   ├── english_*.ff    # Jogo base (nativo)
│       │   ├── patch_*.ff      # DLCs (nativo)
│       │   └── mod_*.ff        # Jogo base (hook)
│       ├── d3d9.dll            # Proxy hook (32 bits)
│       └── zone_loader.ini     # Permite ativar log
│
├── 64_bits/                    # Arquivos para versão 64 bits
    ├── zone/
        ├── english/
        │   ├── english_*.ff    # Jogo base (nativo)
        │   ├── patch_*.ff      # DLCs (nativo)
        │   └── mod_*.ff        # Jogo base (hook)
        ├── d3d9.dll            # Proxy hook (64 bits)
        └── zone_loader.ini     # Permite ativar log

```
- interface_hd.zip
```
|- interface_hd
       |- main
           | - iw_99.iwd (ícones e hud em HD)
           | - localized_english_iw99.iwd (fonte em HD)
```