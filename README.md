# pERP Connect — Downloads

Instaladores oficiais do **pERP Connect**, o agente desktop do ecossistema pERP.
Este repositório contém **apenas os instaladores** (releases) — o código-fonte é privado.

## Download (links fixos — sempre a última versão)

| Sistema | Link |
|---------|------|
| **Windows** (10/11, x64) | [pERP-Connect-Setup.exe](https://github.com/seraf-im/perp-connect-releases/releases/latest/download/pERP-Connect-Setup.exe) |
| **Linux** (Debian/Ubuntu, amd64) | [perp-connect_amd64.deb](https://github.com/seraf-im/perp-connect-releases/releases/latest/download/perp-connect_amd64.deb) |
| **Linux** (Fedora/RHEL, x86_64) | [perp-connect_x86_64.rpm](https://github.com/seraf-im/perp-connect-releases/releases/latest/download/perp-connect_x86_64.rpm) |
| **macOS** (Apple Silicon + Intel, universal) | [pERP-Connect-macos.zip](https://github.com/seraf-im/perp-connect-releases/releases/latest/download/pERP-Connect-macos.zip) |

Os links acima apontam sempre para a **última release publicada** — podem ser usados em sites, e-mails e documentação sem precisar atualizar a versão.

## Instalação

### Windows

1. Baixe e execute o `pERP-Connect-Setup.exe` (não requer administrador).
2. O instalador cria atalhos no Menu Iniciar e na Área de Trabalho, configura o início automático com o Windows e inicia o agente ao final.
3. O instalador ainda não é assinado digitalmente — se o SmartScreen alertar, clique em **Mais informações → Executar assim mesmo**.

### Linux (Debian/Ubuntu)

```bash
sudo apt install ./perp-connect_amd64.deb   # ou: sudo dpkg -i perp-connect_amd64.deb
perp-connect &
```

### Linux (Fedora/RHEL)

```bash
sudo dnf install ./perp-connect_x86_64.rpm
perp-connect &
```

### macOS

1. Baixe e descompacte o `pERP-Connect-macos.zip`.
2. Arraste o `pERP Connect.app` para a pasta **Aplicativos**.
3. O app ainda não é assinado/notarizado — no primeiro uso, clique com o botão direito no app → **Abrir** → **Abrir**. Se o Gatekeeper bloquear mesmo assim: `xattr -dr com.apple.quarantine "/Applications/pERP Connect.app"`.

## O que é o pERP Connect?

Agente local que roda na bandeja do sistema e conecta o pERP (web) aos recursos da sua máquina: sessão autenticada local, proxy seguro com a API e — em fases futuras — impressão silenciosa e contingência offline.
