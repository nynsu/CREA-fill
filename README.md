<p align="center">
  <img src=".github/assets/banner.jpg" alt="CREA-DF ART Banner" width="100%">
</p>

# CREA-DF ART

Extensão para **Google Chrome** e **Microsoft Edge** (Manifest V3) com **Painel Lateral (Side Panel)** voltada à automação do preenchimento de formulários de **ART no portal do CREA-DF**, extraindo dados diretamente de mensagens de texto (WhatsApp/Teams com informações de DSEI e Aldeias) e convertendo coordenadas geográficas automaticamente.

## 🚀 Funcionalidades

- **Extração Inteligente de Mensagens (`parser.js`):**
  - Separa automaticamente os blocos de **Contratante** e **Obra/Aldeia**, com suporte a **múltiplos endereços de obra** em uma mesma mensagem.
  - Converte coordenadas **GMS → Decimal** (`02°37'33"S 46°33'14"W` → `-2.625833`, `-46.553889`) com link direto para conferência no Google Maps.
  - Formata CPF/CNPJ, CEP (com ou sem ponto) e telefone, padronizando automaticamente prefixo `ALDEIA` em maiúsculas, `"S/N"` e `"ZONA RURAL"` quando omitidos.
  - Mantém histórico local das **últimas 5 mensagens** coladas, com botão de colagem direta da área de transferência (`📋 Colar`).
- **Preenchimento Automático das 5 Abas (`content.js`):**
  - **Aba 1 — Dados Iniciais:** Forma de Registro e Participação Técnica configuráveis.
  - **Aba 2 — Contrato/Contratante:** Preenche dados do contratante, dispara a consulta automática de **CEP** no portal do CREA-DF, preenche datas (hoje e +1 ano) e valor padrão (`1.000,00`), preservando campos não informados.
  - **Aba 3 — Obra/Serviço:** Repete o contratante como proprietário (opcional), define **Finalidade** (padrão `Saúde`), datas, coordenadas do 1º endereço e lança automaticamente todos os endereços de obra extraídos.
  - **Aba 4 — Atividades Técnicas e Observações:** Lança múltiplas atividades a partir de **presets salvos** (incluindo presets BIM, subgrupo Elétrica, captura direta da página, sobrescrita de unidade para `un`, `m²` ou `m` e importação/exportação em JSON), além de botão dedicado para **Observações** (opcional).
  - **Aba 5 — Declarações:** Opções de Arbitragem e Acessibilidade configuráveis (padrão `Não Concordo` / `Não`).
- **Interface em Painel Lateral (`sidepanel.html` / `sidepanel.js`):**
  - Visual **Material You 3** com cards recolhíveis, badges de resumo rápido, abas de edição para múltiplos endereços e destaque visual para itens em `m²` sem área informada.
  - Proteção contra ações acidentais com confirmação em 2 cliques, bloqueio contra clique duplo, popup de revisão e indicador de progresso em tempo real.

## 📦 Como Instalar no Navegador

### Pré-requisitos
- **Google Chrome** ou **Microsoft Edge** (baseados em Chromium com suporte a Manifest V3 e Side Panel).

### Passo a Passo

1. Acesse a página de **[Releases](https://github.com/nynsu/CREA-fill/releases/latest)** e baixe o pacote `.zip` da versão mais recente (ou clone este repositório).
2. Extraia o arquivo compactado em uma pasta fixa no seu computador (contendo a pasta `creadf-art-helper`).
3. Abra `chrome://extensions` (no Chrome) ou `edge://extensions` (no Edge).
4. Ative o **Modo do desenvolvedor** (*Developer mode*) no canto superior direito.
5. Clique em **Carregar sem compactação** (*Load unpacked*) e selecione a pasta `creadf-art-helper`.
6. Acesse o formulário de cadastro de ART do **CREA-DF** (`https://art.creadf.org.br/...`), clique no ícone da extensão para abrir o painel lateral e cole a mensagem recebida.

## 🛠️ Tecnologias Utilizadas

- **JavaScript (ES6+)** com arquitetura **Chrome Extensions Manifest V3**
- **Chrome Side Panel API**, **Scripting API** e **Storage API (`chrome.storage.local`)**
- **HTML5 / CSS3** com design system **Material You 3**

## 🔒 Privacidade

Todo o processamento de texto, conversão de coordenadas e preenchimento de formulários ocorre **100% localmente** no navegador do usuário, sem envio de dados a servidores externos. Consulte o arquivo [PRIVACY.md](PRIVACY.md) para detalhes completos sobre permissões e armazenamento local.

## 📄 Licença

Este projeto está licenciado sob a **GNU General Public License v3.0 (GPLv3)** - consulte o arquivo [LICENSE](LICENSE) para mais detalhes. Qualquer projeto derivado deve manter a atribuição de autoria e permanecer sob código aberto.
