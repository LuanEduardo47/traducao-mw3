# Tradução PT-BR Call of Duty: Modern Warfare 3 (2011)

Tradução completa da **Campanha** e **Special Ops** com todas as DLCs para *Call of Duty: Modern Warfare 3 (2011)*.

## Sobre

- **Autor:** JasonBrody47 (Luan Eduardo)
- **Arquitetura:** Compatível com 32 e 64 bits
- **Versões:** Steam e Non-Steam
- **Instalação:** Não substitui nenhum arquivo do jogo

| Menu Principal | Campanha | SpecOps | Cutscene | In-game |
| :---: | :---: | :---: | :---: | :---: |
| ![Menu Principal](pictures/menu_principal.png)| ![Menu Campanha](pictures/menu_campanha.png) | ![SpecOps](pictures/menu_specops.png) | ![Cutscene](pictures/cutscene.png) | ![In-game](pictures/terca_feira_negra.png) |

---

## Builds Testadas e Validadas

| Plataforma | Arquitetura | Build ID | SHA256 |
|------------|-------------|----------|--------|
| Steam | 64 bits | 24615914 | `A97D2BBC7E495E4CF1A3B7E9A021E25B2C7B461D63F2B88D3CFE8782E8DC1023` |
| Steam | 32 bits | 714198 | `EA284F38619FD9B94C5ED5B9184E5C76175E4F56708B04021603F7EDB00E9A85` |
| MULTI6-PLAZA (ISO) | 32 bits | v1.9.461 | `A97D2BBC7E495E4CF1A3B7E9A021E25B2C7B461D63F2B88D3CFE8782E8DC1023` |

---

## Observações Importantes

- **Não substitui arquivos do jogo** — instalação limpa e reversível
- **Compatível com 32 e 64 bits**
- **Funciona nas versões Steam e Non-Steam**

---

## Como Instalar

### 1. Identifique sua versão do jogo
Abra o **Gerenciador de Tarefas** → aba **Detalhes** → procure por `iw5sp.exe` e verifique se é **32 bits** ou **64 bits**.

### 2. Copie os arquivos correspondentes
- Vá na pasta **`64_bits`** (se 64 bits) ou **`32_bits`** (se 32 bits)
- Copie **todo o conteúdo** para a **pasta raiz do jogo** (Nenhum arquivo será substituído)

---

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