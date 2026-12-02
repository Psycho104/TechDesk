# TechDesk: gestione degli interventi di assistenza tecnica

Ideato da Davide Cesari e Federico Esposito

## Problema e contesto

In un centro di riparazione informatica arrivano quotidianamente clienti con dispositivi da sistemare. Senza un unico sistema che raccolga richieste, dispositivi e interventi, diventa complicato ricostruire lo storico di una macchina, capire a che punto è una riparazione o rispondere alle domande del cliente.

TechDesk è pensato per un piccolo centro assistenza e permette di registrare clienti, dispositivi e gli interventi svolti su di essi. È consultabile dal personale e dai clienti, per la parte che li riguarda.

## Utenti

- **Amministratore:** gestisce gli account del personale e dei clienti e vede tutti gli interventi.
- **Tecnico:** vede tutte le assistenze aperte e ne sceglie una da avviare; può aggiornare solo gli interventi che ha avviato.
- **Cliente:** accede in sola lettura e vede soltanto le proprie pratiche e il loro stato.
- **Assistente IA:** usa il sistema tramite un server MCP per conto di un utente che ha fatto l'accesso. Agisce con i permessi di quell'utente e non può fare nulla di più.

La registrazione di nuovi account è riservata al personale: l'amministratore crea gli account dei tecnici, e il personale crea quello del cliente insieme alla sua anagrafica. L'email inserita nell'anagrafica collega il cliente alle sue pratiche. Non è prevista la registrazione libera da parte degli utenti.

## Che cosa fa

- registra clienti (con email) e i loro dispositivi;
- apre una pratica di assistenza per un dispositivo, con il problema segnalato;
- permette al tecnico di avviare un'assistenza aperta, che da quel momento è assegnata a lui;
- permette al tecnico di aggiungere diagnosi e note sulle attività svolte;
- aggiorna lo stato dell'intervento: *preso in carico* (in attesa di un tecnico), *in lavorazione*, *in attesa di ricambi*, *completato*;
- mostra lo storico degli interventi di un cliente o di un dispositivo;
- permette al cliente di vedere lo stato delle sue riparazioni. Diagnosi e note tecniche restano visibili solo al personale.

Tramite MCP, l'assistente IA può cercare un cliente, consultare gli interventi aperti, recuperare lo storico di un dispositivo, aprire una nuova pratica (se l'utente è del personale) o dire a un cliente a che punto è la sua riparazione.

## Che cosa resta fuori

- fatturazione e pagamenti;
- gestione del magazzino e acquisto dei ricambi;
- notifiche via SMS o email;
- registrazione autonoma dei clienti;
- preventivi e loro approvazione.

## Risorse principali

- **Utenti:** account con ruolo (amministratore, tecnico, cliente).
- **Clienti:** anagrafica con email di contatto, collegata a un utente quando ha accesso.
- **Dispositivi:** tipo, marca, modello e numero seriale, appartenenti a un cliente.
- **Interventi:** pratica su un dispositivo, assegnata a un tecnico quando questi la avvia, con uno stato.
- **Aggiornamenti degli interventi:** diagnosi e note sulle attività svolte.

Un cliente ha più dispositivi, un dispositivo ha più interventi nel tempo e un intervento ha più aggiornamenti.