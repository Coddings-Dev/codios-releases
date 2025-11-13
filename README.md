# 🖥️ CodiOS Desktop - Releases

Este repositório contém as releases oficiais do **CodiOS Desktop App** para Windows.

---

## 📖 Sobre o CodiOS

**CodiOS** é um **Sistema Operacional Web** completo que simula um ambiente desktop moderno, permitindo gerenciar e interagir com servidores remotos através de uma interface gráfica intuitiva.

### ✨ Principais Funcionalidades

- 🖥️ **Desktop Completo**: Interface desktop moderna com wallpaper, ícones, taskbar e menu iniciar
- 💻 **Terminal Integrado**: Terminal SSH completo com suporte a múltiplas sessões
- 📁 **Gerenciador de Arquivos**: Navegação e gerenciamento de arquivos remotos via SFTP
- 🌐 **Navegador Web Remoto**: Navegação web através de servidores remotos usando Chrome DevTools Protocol
- 🐳 **Gerenciador Docker**: Visualização e gerenciamento de containers Docker
- 📝 **Editor de Texto**: Editor de código integrado para edição remota de arquivos
- ⚙️ **Configurações**: Painel de configurações completo do sistema
- 📊 **Informações do Sistema**: Monitoramento de recursos e informações do servidor
- 🔧 **Gerenciador de Tarefas**: Visualização e controle de processos em execução
- 🏪 **App Store**: Instalação e gerenciamento de aplicativos adicionais

### 🔌 Comunicação

O CodiOS se comunica com servidores remotos através de:
- **WebSocket** para comunicação em tempo real
- **SSH** para execução de comandos e sessões de terminal
- **SFTP** para transferência e gerenciamento de arquivos

---

## 📦 Releases

As releases são criadas **automaticamente** pelo GitHub Actions quando há push na branch `master` do repositório principal.

Cada release contém:
- 📦 Instalador Windows (`.exe`) - Instalador NSIS completo
- 📋 Arquivo de atualização (`latest.yml`) - Para sistema de auto-update
- 📝 Notas de versão com informações sobre mudanças e melhorias

---

## 🚀 Instalação

### Requisitos

- Windows 10 ou superior
- Conexão com internet (para atualizações automáticas)

### Passos para Instalação

1. Acesse a [página de releases](https://github.com/Coddings-Dev/codios-releases/releases)
2. Baixe o instalador `.exe` da release mais recente
3. Execute o instalador e siga as instruções
4. O CodiOS será instalado e estará pronto para uso!

### Primeira Execução

Após a instalação:
1. Abra o CodiOS Desktop
2. Configure sua primeira conexão SSH através da tela de login
3. Comece a explorar o sistema!

---

## 🔄 Atualizações Automáticas

O CodiOS Desktop inclui um **sistema de atualização automática** integrado:

- ✅ Verifica atualizações automaticamente ao iniciar
- ✅ Verifica atualizações periodicamente (a cada 4 horas)
- ✅ Notifica quando novas versões estão disponíveis
- ✅ Download e instalação automática de atualizações
- ✅ Verificação manual de atualizações disponível

Você sempre terá a versão mais recente do CodiOS sem precisar baixar manualmente!

---

## 📝 Notas de Versão

Consulte as notas de versão em cada release para informações detalhadas sobre:
- 🆕 Novas funcionalidades
- 🐛 Correções de bugs
- ⚡ Melhorias de performance
- 🔒 Atualizações de segurança

---

## 🔗 Links Úteis

- **Repositório Principal**: [Coddings-Dev/codios](https://codios.coddings.com)
- **Documentação**: Consulte o repositório principal para documentação completa
- **Suporte**: Abra uma issue no repositório principal para reportar problemas

---

## 📄 Licença

Consulte o repositório principal para informações sobre licenciamento.

---

**Desenvolvido com ❤️ por [Coddings](https://www.coddings.com)**

