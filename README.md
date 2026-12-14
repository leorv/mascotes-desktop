# 🐾 Clips — Mascote do PC

<p align="center">
  Um pequeno companheiro de desktop que reage aos cliques e tira uma soneca quando o computador fica parado.
</p>

<p align="center">
  <img src="docs/clips.png" alt="Clippy, o clipe animado do Clips, sobre uma pasta azul" width="306">
</p>

O **Clips** é um mascote local feito em Python e PyQt5. Ele fica sobre as janelas, pode ser arrastado pela tela e oferece opções pela bandeja do sistema. Os personagens desenhados no programa acompanham o mouse com os olhos.

> Projeto independente e offline: não lê teclas, não captura a tela e não usa a internet.

## ✨ Recursos

- 🐱 Seis mascotes disponíveis: Clippy, Pretí, Marla, Mochi, Louro José e Zoe.
- 🖱️ Os personagens desenhados acompanham o cursor com os olhos; todos reagem aos cliques.
- 😴 Entra em modo de descanso após 35 segundos sem movimento do mouse.
- 🖐️ Pode ser arrastado para qualquer lugar da tela.
- ⚙️ Salva o mascote escolhido para a próxima execução.
- 🚀 Permite iniciar automaticamente com o computador.
- 🐧 Executáveis para Debian/Ubuntu com X11/Xorg e Windows 10/11 de 64 bits.

## 📥 Download — versão 1.1

Os executáveis estão na mesma [release v1.1](https://github.com/leorv/mascotes-desktop/releases/tag/v1.1), com **Python e PyQt5 incluídos**. Não é necessário instalar essas dependências para usar o mascote.

| Sistema | Executável | Pacote com README e licença |
| --- | --- | --- |
| Windows 10/11 — 64 bits (x64) | [Baixar .exe](https://github.com/leorv/mascotes-desktop/releases/download/v1.1/clips-1.1-windows-x86_64.exe) | [Baixar .zip](https://github.com/leorv/mascotes-desktop/releases/download/v1.1/clips-1.1-windows-x86_64.zip) |
| Debian 12+ / Ubuntu 22.04+ — 64 bits (amd64/x86_64) | [Baixar executável Linux](https://github.com/leorv/mascotes-desktop/releases/download/v1.1/clips-1.1-linux-x86_64) | [Baixar .tar.gz](https://github.com/leorv/mascotes-desktop/releases/download/v1.1/clips-1.1-linux-x86_64.tar.gz) |

### Windows 10/11

Baixe `clips-1.1-windows-x86_64.exe` e abra com dois cliques. Você também pode extrair o pacote `.zip` e abrir o executável que está dentro dele. O mascote abre sem uma janela de terminal.

### Debian / Ubuntu

O mascote exige uma sessão gráfica **X11/Xorg**; Wayland não é suportado. Na pasta do download, dê permissão de execução e abra o programa:

```bash
chmod +x clips-1.1-linux-x86_64
./clips-1.1-linux-x86_64
```

No pacote `.tar.gz`, o executável já tem permissão de execução. Extraia o pacote antes de abrir o programa.

### Preferências e inicialização automática

Clique com o botão direito no mascote para trocar de personagem, espelhar, pausar ou escolher **Sair**. O menu também está disponível pelo ícone na bandeja do sistema.

Mantenha o executável em uma pasta fixa antes de ativar **Iniciar com o computador**. Se mudar o arquivo de lugar, desative e ative novamente essa opção usando o executável no novo local.

### Conferir a integridade do download

No Linux, baixe [SHA256SUMS](https://github.com/leorv/mascotes-desktop/releases/download/v1.1/SHA256SUMS) na mesma pasta do executável ou do pacote e execute:

```bash
sha256sum --ignore-missing --check SHA256SUMS
```

No Windows, baixe [SHA256SUMS-windows.txt](https://github.com/leorv/mascotes-desktop/releases/download/v1.1/SHA256SUMS-windows.txt) e compare o hash listado para o `.exe` com a saída deste comando no PowerShell:

```powershell
Get-FileHash .\clips-1.1-windows-x86_64.exe -Algorithm SHA256
```

## 🚀 Executar pelo código-fonte

Para desenvolver ou executar o script, use Python 3.9 ou mais recente e PyQt5. Baixe o código do repositório e abra um terminal na pasta do projeto.

### Linux

No Ubuntu ou Debian, instale o Python, o suporte a ambientes virtuais e a biblioteca X11:

```bash
sudo apt update
sudo apt install python3 python3-venv libx11-6
```

Crie o ambiente, instale a dependência e execute em uma sessão X11/Xorg:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install PyQt5
python mascote.py
```

Em outras distribuições, instale os pacotes equivalentes pelo gerenciador de pacotes da distribuição.

### Windows

Instale o Python pelo [site oficial](https://www.python.org/downloads/windows/) e execute no PowerShell, na pasta do projeto:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install PyQt5
.\.venv\Scripts\python.exe mascote.py
```

Para abrir sem manter o terminal, use `.\.venv\Scripts\pythonw.exe mascote.py`.

## 🎮 Controles

| Ação | Resultado |
| --- | --- |
| Botão esquerdo + arrastar | Move o mascote pela tela |
| Botão direito | Abre o menu de opções |
| Trocar bichinho | Escolhe outro mascote e salva a preferência |
| Mostrar / esconder | Alterna a visibilidade do personagem |
| Espelhar mascote | Vira o personagem para o outro lado; a escolha vale para todos e fica salva |
| Pausar reações | Mantém o mascote parado |
| Iniciar com o computador | Configura ou remove a inicialização automática |
| Ícone na bandeja do sistema | Mostra o mascote novamente depois de escondê-lo |
| Sair | Encerra o programa |

## 🐾 Mascotes

| Nome | Arquivo de referência |
| --- | --- |
| Clippy | Desenhado diretamente no programa |
| Pretí | [`gato-preto.png`](referencias-mascotes/gato-preto.png) |
| Marla | [`cachorro-golden.png`](referencias-mascotes/cachorro-golden.png) |
| Mochi | [`panda.png`](referencias-mascotes/panda.png) |
| Louro José | [`papagaio.png`](referencias-mascotes/papagaio.png) |
| Zoe | [`yorkshire.png`](referencias-mascotes/yorkshire.png) |

## 📦 Gerar os executáveis

Os scripts de build incluem a licença, executam testes de renderização dos seis mascotes e validam o executável empacotado. Os arquivos são gerados em `dist/`.

### Linux — com Docker

Com Docker instalado, execute na pasta do projeto:

```bash
bash scripts/build-linux.sh
```

O build usa Ubuntu 22.04 e gera o executável, o pacote `.tar.gz` e `SHA256SUMS`. As versões de PyQt5 e PyInstaller estão em [`requirements-build.txt`](requirements-build.txt).

### Windows — com Python 3.11 de 64 bits

No Windows, abra o PowerShell na pasta do projeto e execute:

```powershell
py -3.11 -m venv .venv
Set-ExecutionPolicy -Scope Process Bypass
.\.venv\Scripts\Activate.ps1
.\scripts\build-windows.ps1
```

O script instala as dependências de [`requirements-build-windows.txt`](requirements-build-windows.txt) e gera o `.exe` sem console, o pacote `.zip` e `SHA256SUMS-windows.txt`.

### Builds e validação no GitHub Actions

O [workflow da release](.github/workflows/release.yml) gera os pacotes Linux e Windows a partir da mesma tag. O Linux é testado em Ubuntu 22.04, Debian 12 e Ubuntu 24.04. O Windows é testado no Windows Server 2022 do GitHub Actions.

Os testes verificam os seis personagens em 36 combinações de pose e espelhamento, a renderização do executável, o ícone da bandeja e a configuração de inicialização automática.

## 🛠️ Solução de problemas

### Linux: “A biblioteca X11 não está disponível”

Instale a biblioteca X11 e confirme que está em uma sessão X11/Xorg:

```bash
sudo apt install libx11-6
echo "$XDG_SESSION_TYPE"
```

Se o segundo comando mostrar `wayland`, escolha uma sessão **Xorg** na tela de login e execute novamente.

### Linux: “No module named PyQt5”

Ative o ambiente virtual antes de executar o programa e instale o PyQt5 nele:

```bash
source .venv/bin/activate
python -m pip install PyQt5
```

### Windows: o comando `python` não foi encontrado

Ao executar pelo código-fonte, use os comandos com `py` e `.\.venv\Scripts\python.exe` da seção de instalação. Para o executável `.exe` da release, Python não é necessário.

### O mascote parece não abrir

O programa pode já estar em execução. Verifique a bandeja do sistema antes de iniciar outra cópia. O Clips impede automaticamente duas instâncias simultâneas.

## 📁 Estrutura do projeto

```text
.
├── .github/workflows/          # Builds e publicação no GitHub
├── docs/clips.png              # Imagem de apresentação do README
├── packaging/                  # Ambiente de build Linux e notas da release
├── referencias-mascotes/       # Referências visuais dos personagens
├── scripts/                    # Builds Linux/Windows e testes de renderização
├── mascote.py                  # Aplicativo
├── requirements-build.txt      # Dependências de build Linux
├── requirements-build-windows.txt
├── LICENSE
└── README.md
```

## 📄 Licença

Este projeto é distribuído como software livre sob a **[GNU General Public License v3.0 ou posterior](LICENSE)** (GPL-3.0-or-later).

Você pode usar, estudar, modificar e redistribuir o projeto, desde que respeite os termos da licença. A GPL também garante que versões modificadas e redistribuídas continuem disponíveis sob a mesma licença.
