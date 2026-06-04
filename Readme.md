# AI Assistant for Selling in Facebook

Sistem otomasi berbasis AI untuk mempermudah proses penjualan barang di Facebook Marketplace maupun Grup Facebook menggunakan **n8n** sebagai orkestrator utamanya.

## 🚀 Fitur Utama
* **Google Form Integration:** Input data barang (nama, deskripsi, harga) langsung melalui Google Form.
* **Instant Webhook Connection:** Pengiriman data dari Google Form ke n8n secara *real-time* via Google Apps Script.
* **AI Processing Workflow:** Automasi pengolahan variabel input, perbaikan teks (*autocorrect*), dan manajemen penulisan draf jualan.

## 🛠️ Arsitektur & Integrasi Teknis
1. **Frontend:** Google Forms
2. **Webhook Trigger:** Google Apps Script (`onSubmit` Event)
3. **Backend / Automation:** n8n Workflow (Self-hosted / Cloud via Ngrok Tunneling)

## 📝 Kode Google Apps Script (Webhook)
Gunakan kode berikut pada Google Apps Script Anda (pemicu `On form submit`):

WEBHOOK documentation
```javascript
function onSubmit(e) {
  var webhookUrl = "YOUR_PRODUCTION_WEBHOOK_URL_HERE"; 
  var formResponse = e.response;
  var itemResponses = formResponse.getItemResponses();
  var data = {
    "email_pendaftar": formResponse.getRespondentEmail(),
    "waktu_submit": formResponse.getTimestamp()
  };
  
  for (var i = 0; i < itemResponses.length; i++) {
    var itemResponse = itemResponses[i];
    data[itemResponse.getItem().getTitle()] = itemResponse.getResponse();
  }
  
  var options = {
    'method' : 'post',
    'contentType': 'application/json',
    'payload' : JSON.stringify(data)
  };
  UrlFetchApp.fetch(webhookUrl, options);
}
