# Histórico, Especificações e Contexto do Projeto: Formatador de Dicas LogCTe

> **Finalidade deste arquivo**: Servir como base de conhecimento e contexto completo para iniciar novos chats de desenvolvimento sem perder nenhuma decisão, regra ou detalhe do projeto.

---

## 1. Visão Geral do Projeto

- **Nome da Aplicação**: Formatador de HTML / Editor de Orientações (Dicas) - LogCTe
- **Diretório Oficial**: `C:\Gemini\LogCTe\Formatador de dicas\`
- **Arquivo Principal**: `C:\Gemini\LogCTe\Formatador de dicas\index.html`
- **Ambiente de Destino**: O código HTML gerado por este aplicativo é inserido no sistema da **LogCTe**, que utiliza um **CKEditor 4.22.1 (revision 4a1fb11f44)** com restrições e sensibilidades específicas de layout.

---

## 2. Regras Rígidas de Formatação do LogCTe

O sistema LogCTe é extremamente sensível à estrutura do HTML gerado. As seguintes regras foram estabelecidas e lapidadas ao longo de todos os testes:

1. **Envelope Obrigatório**:
   - Todo código final (seja formatado ou gerado no editor) **deve** ser envelopado exatamente por:
     ```html
     <div style="font-size:17px;">[CONTEÚDO]</div>
     ```
   - Não devem existir múltiplas `<div>` aninhadas desnecessárias no corpo do texto.

2. **Minificação e Eliminação de Vácuos**:
   - No LogCTe, quebras de linha físicas (`\n`, `\r`, `\t`) e espaçamentos entre tags (`>   <`) causam "vácuos" imensos entre os parágrafos.
   - Por isso, ao copiar ou salvar o HTML gerado, o código deve ser **minificado/comprimido** (`html.replace(/\n/g, '').replace(/>\s+</g, '><')`).
   - O único elemento separador legítimo de frases/parágrafos deve ser a tag `<p>...</p>`.

3. **Tags Específicas**:
   - **Negrito**: usar obrigatoriamente `<b>` (nunca `<strong>`).
   - **Itálico**: usar `<i>` (nunca `<em>`).
   - **Sublinhado**: usar `<u>`.
   - **Títulos**: usar `<h1>`, `<h2>`, `<h3>` (sem estilos inline poluídos de fonte).
   - **Texto normal**: texto em parágrafo `<p>` sem tags extras de fonte.
   - **Listas**: suportar `<ul>` e `<ol>`.

4. **Tratamento de Caracteres Especiais e Acentos**:
   - **Sem entidades HTML para acentos**: Não permitir que acentos virem entidades como `&aacute;`, `&eacute;`, `&ccedil;`. Devem permanecer caracteres legíveis (`á`, `é`, `ç`).
   - **Remoção de `&nbsp;`**: Devem ser convertidos em espaços comuns (` `) para evitar desconfiguração de texto.
   - Todo HTML gerado passa por um decodificador via `<textarea>` antes de ser copiado ou baixado.

5. **Cores e Alinhamento**:
   - O editor deve reconhecer e preservar alinhamento (`text-align: center`, etc.), cor de fonte (`color`) e cor de fundo (`background-color`), permitindo edições personalizadas.

---

## 3. Estrutura Atual do Aplicativo (`index.html`)

A interface é moderna, baseada em abas de navegação superiores:

### Aba 1: ⚙️ Formatador de HTML
- **Objetivo**: Recebe textos copiados de outras fontes (e-mails, sites, PDFs, notas) e higieniza sumariamente.
- **Painéis**:
  - Painel esquerdo: `Texto / HTML de Origem` (área editável `contenteditable`).
  - Painel direito: `Código formatado` (`textarea` somente leitura).
  - Contadores de caracteres em tempo real em ambos os lados.
- **Ações**:
  - `✨ Formatar`: Varre o conteúdo, remove atributos de estilo inline redundantes, limpa links, converte `<strong>/<em>` em `<b>/<i>`, transforma quebras em parágrafos, higieniza blocos vazios, minifica e envolve na `<div style="font-size:17px;">`.
  - `🔄 Otimizar (Max 7500)`: Reprocessa o resultado com compactação estrutural, informa o total economizado e bloqueia a cópia enquanto o HTML ultrapassar 7.500 caracteres.
  - `🗑️ Limpar`: Limpa ambos os lados.
  - `📋 Copiar código formatado`: Copia o código limpo diretamente para a área de transferência.

### Aba 2: ✏️ Criar / Editar Orientação
- **Objetivo**: Editor visual de texto rico (WYSIWYG) baseado no CKEditor 4 oficial.
- **Configuração do CKEditor 4**:
  - CDN: `https://cdn.ckeditor.com/4.22.1/standard-all/ckeditor.js`
  - Plugins ativos: `colorbutton,panelbutton,floatpanel,justify`
  - Toolbar configurada:
    - `Format` (Normal, Título 1, Título 2, Título 3)
    - Estilos básicos: `Bold` (`<b>`), `Italic` (`<i>`), `Underline` (`<u>`), `RemoveFormat`
    - Parágrafo: `NumberedList`, `BulletedList`, `JustifyLeft`, `JustifyCenter`, `JustifyRight`, `JustifyBlock`
    - Links: `Link`, `Unlink`
    - Cores: `TextColor`, `BGColor` (com paleta padrão e seletor de cores)
    - Documento: `Source` (para ver/editar o código-fonte diretamente)
  - `allowedContent: true` e `pasteFilter: null`: Garantem que colagens preservem 100% da formatação original (cores, alinhamentos, listas).
  - `entities: false`, `basicEntities: false`, `entities_latin: false`, `entities_greek: false`: Impedem conversão de acentos em código escapado.
- **Ações**:
  - `📋 Copiar código HTML do Editor`: Higieniza e compacta o HTML, remove estilos herdados/redundantes, converte cores para notação curta, remove `&nbsp;`, normaliza as tags obrigatórias, envolve na div de 17px e copia.
  - `💾 Salvar arquivo HTML`: Pega exatamente o mesmo código final limpo e dispara o download de um arquivo `.html` chamado `Dica_DD-MM-YYYY.html` com a data atual.

### Aba 3: 📁 Importação em Lote
- Aba presente na navegação para expansão futura do fluxo de trabalho.

---

## 4. Problemas Resolvidos e Aprendizados Técnicos

1. **Aviso de EOL do CKEditor 4 ("This CKEditor 4.22.1 version is not secure...")**:
   - O CDN oficial exibe uma notificação vermelha persistente na tela.
   - **Solução aplicada**: Inserção de CSS `.cke_notifications_area { display: none !important; }` e configuração `CKEDITOR.config.versionCheck = false;`.
2. **Editor Sumindo da Tela (Crash de Inicialização)**:
   - Ocorreu ao tentar adicionar `underline` e `link` na propriedade `extraPlugins`. Como eles já são nativos, o CKEditor tentava buscá-los em URLs externas inexistentes (404), travando o editor.
   - **Solução aplicada**: Apenas plugins que precisam ser ativados manualmente ficam em `extraPlugins` (`colorbutton,panelbutton,floatpanel,justify`).
3. **Perda de Alinhamento e Cores ao Colar**:
   - Inicialmente havia sido configurado `enterMode: CKEDITOR.ENTER_BR`, o que destruía as tags `<p style="text-align:center">` e convertia em quebras simples, perdendo o alinhamento.
   - **Solução aplicada**: Voltou-se para o modo padrão de parágrafo, adicionou-se `allowedContent: true`, `pasteFilter: null` e o plugin `justify`.
4. **Caracteres Acentuados Destruídos (`&aacute;`, etc.)**:
   - Resolvido desativando as tabelas de entidades do CKEditor e passando a string final por um decodificador DOM (`document.createElement('textarea')`).
5. **Cópia informava sucesso sem alterar a área de transferência**:
   - A causa era o uso exclusivo de `document.execCommand('copy')`, que pode ser bloqueado silenciosamente pelos navegadores atuais.
   - A exportação passou a usar `navigator.clipboard.writeText()` com fallback verificado e mensagem real de erro.
6. **HTML excedendo o limite de 7.500 caracteres**:
   - Cores RGB são reduzidas para hexadecimal curto quando possível, estilos pretos/default e estilos herdados são removidos, spans repetidos são fundidos e entidades `&gt;` são gravadas como `>`.
   - Sequências de `&lt;` usadas como marcadores são convertidas para chevrons Unicode seguros, evitando entidades longas sem criar tags inválidas.
   - Os contadores exibem o tamanho exato do HTML exportado; copiar e salvar ficam bloqueados quando o limite é excedido.

---

## 5. Próximos Passos / Funcionalidades Pendentes

1. **Implementação da Aba "Importação em Lote"**:
   - Desenvolvimento da funcionalidade para carregar, formatar e exportar múltiplas dicas/orientações de uma vez.

---

## 6. Prompt Modelo para Iniciar um Novo Chat

Copie e cole o bloco abaixo ao iniciar um novo chat com qualquer assistente de IA:

```markdown
Olá! Estou trabalhando no projeto "Formatador de Dicas LogCTe", localizado em "C:\Gemini\LogCTe\Formatador de dicas\index.html".

Contexto e regras essenciais do projeto:
1. Trata-se de uma aplicação web (HTML/JS puro) que formata e edita orientações para o sistema LogCTe (que utiliza CKEditor 4.22.1).
2. Todo HTML exportado DEVE ser envelopado em `<div style="font-size:17px;">...</div>`.
3. O código HTML final deve ser estritamente minificado (sem quebras de linha \n físicas ou espaços entre tags) para não causar "vácuos" de parágrafo no LogCTe. O separador de frases deve ser a tag <p>.
4. Tags obrigatórias: <b> para negrito (não <strong>), <i> para itálico (não <em>), <u> para sublinhado. Títulos h1, h2, h3.
5. Não transformar acentos em entidades HTML (devem permanecer á, é, ç, etc) e remover &nbsp;.
6. A interface possui abas: "Formatador de HTML" e "Criar / Editar Orientação" (com CKEditor 4 standard-all integrado com botões de alinhamento, cores de texto/fundo, links e download do arquivo Dica_DD-MM-YYYY.html).

Consulte o arquivo "C:\Gemini\LogCTe\Formatador de dicas\HISTORICO_E_CONTEXTO.md" para detalhes aprofundados sobre problemas já solucionados e a arquitetura.

Como podemos prosseguir hoje?
```
