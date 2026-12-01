# Tela da Rapaziada

**Compartilhamento de tela para Windows em salas locais.**

O aplicativo usa WebRTC ponto a ponto pela rede Radmin VPN. Perfis e salas ficam no computador. Este repositório publica os instaladores e as atualizações do aplicativo.

[Baixar a versão mais recente](https://github.com/devcostinha/Tela-da-Rapaziada/releases/latest) · [Ver todas as versões](https://github.com/devcostinha/Tela-da-Rapaziada/releases)

## Instalação e uso

1. Baixe o instalador EXE na página da versão. O nome pode incluir o número da versão.
2. Se a release oferecer um arquivo SHA-256, compare o valor com o resultado de `Get-FileHash -Algorithm SHA256 -LiteralPath 'CAMINHO_DO_INSTALADOR.exe'` no PowerShell.
3. Instale o aplicativo e conecte os participantes à mesma rede Radmin VPN. Compartilhe os dados de acesso diretamente com os participantes.
4. Abra uma sala e convide os participantes. Se alguém não aparecer, o diagnóstico do app permite tentar a conexão direta pelo IP da rede VPN.

Desde a versão 0.3.1, o aplicativo oferece atualização ao iniciar e preserva perfis e salas locais.

## Compatibilidade

- Windows 10 ou 11 de 64 bits.
- O isolamento de áudio por processo exige Windows 10 build 20348 ou superior.
- O áudio do Discord aberto no navegador é tratado junto com o áudio do navegador.
- Os instaladores ainda não têm assinatura digital comercial.

## Suporte

Abra uma [issue](https://github.com/devcostinha/Tela-da-Rapaziada/issues) com a versão do app, a versão do Windows e os passos para reproduzir. Oculte endereços IP, dados de acesso e nomes de perfil nas capturas ou registros.
