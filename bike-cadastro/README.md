# Sistema de Inscrição Passeio de Bike

Este projeto permite criar um sistema de inscrição online para eventos de ciclismo, usando apenas HTML e Google Sheets, sem servidor.

## Como funciona
- O participante preenche o formulário no site.
- Os dados são enviados automaticamente para uma planilha do Google Sheets.
- Um QR Code é gerado para cada inscrito, facilitando o check-in no evento.

## Passo a passo

### 1. Criar a planilha no Google Sheets
- Crie uma planilha chamada **Inscritos Passeio de Bike**.
- Na primeira linha, coloque os títulos: `nome | telefone | email | pago | qrcode`
- Na coluna `qrcode`, use a fórmula:
  ```
  =IMAGE("https://chart.googleapis.com/chart?chs=150x150&cht=qr&chl=" & ENCODEURL("Nome: " & A2 & " | Tel: " & B2 & " | Email: " & C2 & " | Pago: " & D2))
  ```

### 2. Google Apps Script
- No Google Sheets, vá em Extensões > Apps Script.
- Cole o código abaixo:
  ```javascript
  function doPost(e) {
    var ss = SpreadsheetApp.getActiveSpreadsheet();
    var sheet = ss.getActiveSheet();
    var data = JSON.parse(e.postData.contents);
    var qrData = "Nome: " + data.nome + " | Tel: " + data.telefone + " | Email: " + data.email + " | Pago: " + data.pago;
    var qrUrl = "https://chart.googleapis.com/chart?chs=150x150&cht=qr&chl=" + encodeURIComponent(qrData);
    sheet.appendRow([data.nome, data.telefone, data.email, data.pago, qrUrl]);
    return ContentService.createTextOutput("Inscrição com QR Code gerada!");
  }
  ```
- Implemente como Web App: Executar como "Você", acesso "Qualquer pessoa".
- Copie a URL do Web App.

### 3. Formulário HTML
- Edite o arquivo `index.html` e cole a URL do Web App no local indicado.
- Hospede o arquivo online (Netlify, GitHub Pages, etc).

## Hospedagem gratuita
- Netlify: https://netlify.com
- GitHub Pages: https://pages.github.com

## Observações
- O sistema só funciona online (não funciona em localhost por causa do CORS).
- A planilha pode ser personalizada com mais campos.
- O QR Code facilita o check-in dos participantes.

## Licença
Projeto gratuito para uso comunitário e educacional.
