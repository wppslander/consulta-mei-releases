# Consulta MEI — Downloads

Repositório oficial de distribuição dos binários do **Consulta MEI**.

## 📥 Download da Versão Mais Recente

- **Windows — Instalador (recomendado):** [ConsultaMEI_Setup.exe](https://github.com/wppslander/consulta-mei-releases/releases/latest/download/ConsultaMEI_Setup.exe)
- **Windows — Portátil (sem instalação):** [consulta_mei.exe](https://github.com/wppslander/consulta-mei-releases/releases/latest/download/consulta_mei.exe)
- **Linux (x86_64):** [consulta_mei_linux](https://github.com/wppslander/consulta-mei-releases/releases/latest/download/consulta_mei_linux)
- **Todas as versões e notas de lançamento:** [GitHub Releases](https://github.com/wppslander/consulta-mei-releases/releases/latest)

## 💻 Como Executar

- **Windows (Instalador):** Baixe e execute `ConsultaMEI_Setup.exe`. Instala no perfil do usuário (sem exigir administrador), cria atalhos na Área de Trabalho e no Menu Iniciar e registra desinstalador no Windows.
- **Windows (Portátil):** Baixe `consulta_mei.exe` e dê um duplo clique para abrir.
- **Linux (x86_64):** Baixe `consulta_mei_linux`, dê permissão de execução e execute:
  ```bash
  chmod +x consulta_mei_linux && ./consulta_mei_linux
  ```

> **Aviso do Windows SmartScreen:** Como o executável ainda não possui certificado digital comercial, o Windows pode exibir *"O Windows protegeu o computador"*. Clique em **Mais informações** → **Executar assim mesmo**.

## ⚠️ Aviso sobre os Dados

> **Aviso sobre atualização dos dados:** As consultas utilizam bases e APIs públicas alimentadas pelos Dados Abertos da Receita Federal. Devido à periodicidade e às regras de atualização dessas bases públicas, informações cadastrais, enquadramento no **MEI** e opção pelo **Simples Nacional** podem apresentar atraso em relação a alterações recentes. Para casos críticos, confirme diretamente nos portais oficiais da Receita Federal ou do Simples Nacional.

## 🔒 Verificação de Integridade

Todas as versões acompanham o arquivo `SHA256SUMS.txt` nos assets da release para conferência dos hashes SHA-256 dos binários baixados.
