# WhatsApp Wrapped

Gerador estático de retrospectivas de conversas exportadas do WhatsApp, inspirado no Exílio Wrapped.

## Uso

1. No WhatsApp, abra a conversa e escolha Exportar conversa, preferencialmente sem mídia.
2. Informe nome do grupo, ano-base e formato da data.
3. Selecione o ZIP ou TXT exportado e gere a retrospectiva.

## Executar localmente

Na raiz, execute `python -m http.server 8000` e acesse `http://localhost:8000`. Não há instalação de dependências ou build.

## GitHub Pages

Settings → Pages → Deploy from a branch → main → / (root) → Save.

## Privacidade e limites

O processamento é local, sem envio de dados ou armazenamento automático. O ZIP deve ser uma exportação comum (não um backup criptografado), com até 150 MB e TXT de até 80 MB. ZIPs armazenados ou Deflate são suportados, usando DecompressionStream nativo; navegadores incompatíveis podem receber o TXT extraído. Formatos de data DMY, MDY e YMD, cabeçalhos iOS e Android e mensagens multilinha são tratados por heurísticas. Marcadores de mídia em português e inglês são reconhecidos parcialmente; mensagens de sistema podem ser classificadas incorretamente em formatos não previstos. A exportação pode não cobrir o ano completo. Frases candidatas são selecionadas por presença de sinais de risada, não por interpretação semântica. Confira antes de compartilhar. Empates em rankings são ordenados alfabeticamente; premiações incluem co-líderes. A exportação PNG depende de Canvas; compartilhamento direto depende da Web Share API e contexto seguro.

## Estrutura

- index.html: interface responsiva e estilos.
- app.js: leitor ZIP, parser, estatísticas, visualizações, quiz e cartões PNG.
