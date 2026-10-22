# Moto G4 Linux

Um Linux nativo para dar uma segunda vida ao Moto G4 Plus: teclado de toque,
abas SSH, Wi-Fi salvo, Tailscale, áudio e ditado. O protótipo liga e desliga sem
PC e usa Alpine, Xorg, xterm/tmux e uma interface Python/Tk.

**Estado:** código experimental, validado numa unidade XT1640 / athene P2A,
2 GB / 32 GB. Não há instalador universal nem imagem pública pronta. O kernel é
3.10.108; suspensão, bloqueio de tela, fones/BT/modem e outros modelos continuam
pendentes. [Matriz completa](https://github.com/holiveiraa/moto-g4-linux/wiki/Hardware-Status).

## Instale com seu agente

Abra o repositório no Codex, Claude Code ou agente local e envie:

> Quero instalar o Moto G4 Linux no celular conectado por USB. Leia AGENTS.md
> e docs/agent-installation.md. Inspecione meu aparelho e computador, confirme a
> compatibilidade, prepare backups privados verificados e faça o build. Antes
> de desbloquear, formatar ou gravar, mostre o plano exato e aguarde minha
> autorização. Use minhas próprias chaves e firmware, sem copiar outra identidade.

O [guia para agentes](https://github.com/holiveiraa/moto-g4-linux/wiki/Agent-Installation) organiza as fases e os critérios
para avançar. A pessoa ainda aceita os avisos físicos, entra nas próprias contas
e informa segredos diretamente nos formulários.

Depois: Wi-Fi pelo painel, cadastro Tailscale por QR e favoritos SSH com senha
opcional. O microfone transcreve com sua chave Groq e insere na aba sem Enter.
[Guia de uso](https://github.com/holiveiraa/moto-g4-linux/wiki/User-Guide).

## Explore

[Documentação](https://github.com/holiveiraa/moto-g4-linux/wiki/Home) · [Instalação](https://github.com/holiveiraa/moto-g4-linux/wiki/Installation) ·
[Build](https://github.com/holiveiraa/moto-g4-linux/wiki/Building) · [Arquitetura](https://github.com/holiveiraa/moto-g4-linux/wiki/Architecture) ·
[Diagnóstico](https://github.com/holiveiraa/moto-g4-linux/wiki/Troubleshooting) · [Contribuir](https://github.com/holiveiraa/moto-g4-linux/wiki/Contributing) ·
[Créditos](https://github.com/holiveiraa/moto-g4-linux/wiki/Credits) · [Wiki](https://github.com/holiveiraa/moto-g4-linux/wiki).

Código próprio, documentação e arte: MIT, com exceções de kernel/lk2nd em
[LICENSES/README.md](https://github.com/holiveiraa/moto-g4-linux/wiki/Licenses). Firmware, chaves e dados particulares
não são distribuídos. [README completo em inglês](https://github.com/holiveiraa/moto-g4-linux/blob/main/README.md).
