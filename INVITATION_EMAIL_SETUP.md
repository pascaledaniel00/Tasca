# Configurazione email inviti Tasca

Il codice degli inviti utilizza il Cloudflare Worker già esistente e Resend per spedire le email. La chiave Resend resta esclusivamente come secret del Worker: non inserirla mai in `app.js`, in `index.html` o in altri file pubblici.

## 1. Configurare Resend

1. Crea un account su https://resend.com/.
2. In Resend apri **Domains** e aggiungi un dominio email che controlli.
3. Pubblica nel DNS del dominio tutti i record richiesti da Resend (SPF, DKIM e gli eventuali record aggiuntivi indicati).
4. Attendi che Resend segnali il dominio come verificato.
5. In **API Keys**, crea una chiave con permesso di invio email e copiala. Non inserirla nel repository.

Nota: il mittente di prova `onboarding@resend.dev` non è adatto agli inviti reali verso indirizzi esterni; serve un dominio verificato e un mittente appartenente a quel dominio.

## 2. Aggiungere i valori al Worker Cloudflare

Nel dashboard Cloudflare:
1. Apri **Workers & Pages** → Worker **tasca**.
2. Vai in **Settings** → **Variables and Secrets**.
3. Aggiungi:
   - `RESEND_API_KEY`: tipo **Secret**, valore la chiave API creata su Resend.
   - `INVITE_FROM_EMAIL`: tipo **Text**, valore ad esempio `Tasca <inviti@tuodominio.it>`, usando il mittente verificato su Resend.
4. Salva e fai **Deploy** del Worker se Cloudflare lo richiede.

Non condividere la chiave API in chat e non inserirla in GitHub.

## 3. Verifica

Dopo la configurazione:
1. Apri Tasca e crea un invito verso un indirizzo email esterno che puoi controllare.
2. Tasca deve mostrare **Invito inviato via email**.
3. Verifica Posta in arrivo e Spam.
4. Apri il pulsante **Accetta l’invito** e completa l'accesso/registrazione con lo stesso indirizzo destinatario.

Se l'invio fallisce, Tasca mostra un messaggio esplicito e mantiene il link copiabile come alternativa. La creazione del link e l'invio dell'email sono due operazioni distinte: un errore email non annulla automaticamente l'invito già creato.
