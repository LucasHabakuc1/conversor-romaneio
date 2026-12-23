# Conversor de Romaneio (Romaneio → Planilha)

Converte os PDFs de romaneio em planilha Excel. Você carrega um ou mais PDFs e ele monta as linhas com pedido, cliente, NF, data, produto, cidade, caixas e peso.

- Confere a soma lida com a linha "Totais" do PDF e avisa quando não bate
- Lê também PDF escaneado (imagem), reconhecendo o texto no próprio navegador
- Item com 0 kg aparece como CORTE na NF
- Copia coluna por coluna ou baixa em Excel (.xlsx)
- Tema claro e escuro

## Abrir online

https://lucashabakuc1.github.io/conversor-romaneio/

## Como usar no computador

1. Baixe em **Code → Download ZIP** e extraia.
2. Abra o `index.html` no navegador.
3. Carregue os PDFs do romaneio e clique em **Converter**.

Os PDFs são lidos no próprio navegador e não são enviados a lugar nenhum. É preciso internet para carregar as bibliotecas (pdf.js, ExcelJS e, para PDF escaneado, o leitor de texto).
O `.gitignore` bloqueia TXT, PDF e planilhas, para nenhum arquivo da empresa entrar aqui por engano.
