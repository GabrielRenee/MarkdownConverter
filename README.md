# Markdown Converter - PDF & DOCX

Conversor local de Markdown para PDF e DOCX com preview em tempo real e personalização visual. Funciona 100% no navegador, sem backend ou instalação.

## Funcionalidades

- **Editor split view** — painel de edição Markdown à esquerda, preview renderizado à direita (atualização em tempo real)
- **Personalização visual** — fonte, tamanho, cor do texto e cor de fundo configuráveis
- **Contraste automático** — ao alterar cor de texto ou fundo, o par oposto se ajusta automaticamente para manter legibilidade
- **Exportação PDF** — gera arquivo A4 com formatação completa e cor de fundo aplicada em toda a página
- **Exportação DOCX** — gera arquivo `.docx` nativo e editável (compatível com Word, LibreOffice, Google Docs)
- **Suporte completo a Markdown** — headings, negrito, itálico, listas, tabelas, blocos de código, citações, links, linhas horizontais

## Como usar

1. Abra o arquivo `MarkdownConverter.html` diretamente no navegador (Chrome, Firefox ou Edge)
2. Digite ou cole seu conteúdo Markdown no painel esquerdo
3. Ajuste fonte, tamanho e cores na barra de ferramentas superior
4. Clique em **Exportar PDF** ou **Exportar DOCX**

O arquivo exportado será nomeado `MarkdownEmPdf.pdf` ou `MarkdownEmPdf.docx`.

## Requisitos

- Navegador moderno (Chrome, Firefox ou Edge)
- Conexão com internet (para carregar bibliotecas via CDN na primeira abertura)
- Abrir o arquivo `.html` localmente (`file://`) — não funciona dentro de portais corporativos com CSP restritiva (SharePoint, Teams embed, etc.)

## Bibliotecas utilizadas (via CDN)

| Biblioteca | Versão | Função |
|---|---|---|
| [marked.js](https://github.com/markedjs/marked) | 4.3.0 | Parsing de Markdown para HTML |
| [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) | 0.10.1 | Exportação para PDF |
| [docx](https://github.com/dolanmiu/docx) | 9.7.1 | Geração de DOCX nativo |
| Google Fonts | — | Roboto, Merriweather, Open Sans |

## Estrutura

```
MarkdownConverter.html    # Aplicação completa (arquivo único)
README.md                 # Este arquivo
```

## Limitações

- Requer internet para carregar as bibliotecas CDN (não funciona offline)
- Não suporta upload de arquivos `.md` (cole o conteúdo manualmente)
- Não funciona em ambientes com Content Security Policy restritiva (portais corporativos que bloqueiam scripts externos)

## Licença

Uso livre.
