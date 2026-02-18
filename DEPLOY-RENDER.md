# Publicar (Render) — Link pronto e gravando na planilha

Este projeto é **full-stack** (Vite + Node/Express + TRPC) e já está preparado para deploy no **Render** via `render.yaml`.

## 1) Pré-requisito (Google Sheets)
1. No Google Cloud, crie/tenha um **Service Account** com acesso à API do Google Sheets.
2. Baixe o JSON da credencial.
3. Abra sua planilha e **Compartilhe** com o e-mail do Service Account (permissão **Editor**).

## 2) Deploy no Render (sem programar)
1. Acesse o Render e clique em **New +** → **Blueprint**.
2. Faça upload do seu projeto (ou conecte um repositório Git) e selecione este diretório.
3. O Render vai ler o `render.yaml` e criar o serviço automaticamente.

## 3) Variáveis de ambiente (obrigatórias)
No serviço criado, abra **Environment** e preencha:

- `GOOGLE_SHEETS_CREDENTIALS`  
  Cole o JSON **inteiro** em uma única linha.

- `JWT_SECRET`  
  Qualquer valor longo e aleatório.

As variáveis abaixo já vêm com padrão, mas você pode ajustar:
- `GOOGLE_SHEETS_SPREADSHEET_ID` = `1vaJISZ0ClGdg2LHqB0gcsJyCduicUwBjaIRH7kyY_YA`
- `GOOGLE_SHEETS_SHEET_NAME` = `4° SEMANA FEVEREIRO 2026`

> Importante: o nome da aba precisa ser **idêntico** ao da planilha.

## 4) Resultado
Ao finalizar o deploy, o Render exibirá um **link público** do seu site.

## Observações
- Se o deploy subir, mas não escrever na planilha: quase sempre é **permissão de compartilhamento** da planilha com o service account.
