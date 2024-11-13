Welcome to the pagopa-wisp-converter wiki!

# /payments
```mermaid
flowchart TD
    A((Inizio)) --> B[Elimina timer su RPT]

    subgraph convert
    B --> C[Recupera RPTRequestEntity dal database]
    C --> E
    E[Estrai dati sessione da RPTRequestEntity] --> F[Salva RT come stato REDIRECT]
    F --> G[Genera posizione debitoria tramite API GPD]
    G --> H[Salva mappatura richiesta in cache per generazione RT]
    H --> I[Esegui chiamata al servizio di checkout]
    I --> J[Salva mappatura del carrello in cache]
    J --> K[Imposta timer eCommerce per ciascun avviso nel carrello]
    K --> L[Restituisci URI di reindirizzamento]
    
    
    end
    L --> U(((Fine)))
    convert --> |Exception| Q[Registra messaggio di errore e invia RTKo]
    Q --> R{Eccezione è AppException?}
    R -->|Sì| S[Lancia nuovamente AppException]
    R -->|No| T[Lancia nuova AppException con codice errore]
    T --> U
    S --> U

    style convert fill:#FFB793
```

# /receipt/ok
```mermaid
flowchart TD
    subgraph main_flow [Flusso principale]
        A[Inizio: sendOkPaaInviaRtToCreditorInstitution] --> B[Converti payload in richiesta PaSendRTV2]
        B --> C[Recupera dati di configurazione dalla cache]
        C --> D[Recupera mapping NAV-IUV dalla cache]
        D --> E[Usa paymentNote per ottenere i dati di sessione]
        E --> F[Recupera stazione dalla cache e estrai ricevuta da richiesta]
        
        %% Controllo stazione su GPD
        F --> G{Stazione è abilitata su GPD?}
        G -->|Sì| H[Genera report per RT non generabile]
        
        %% Processo alternativo se stazione non è su GPD
        G -->|No| J[Estrai RPT richiesti da sessionData]
        J --> K[Itera su ciascun RPT estratto]
        
        %% Iterazione e invio RPT per ciascun elemento
        K --> L[Clona e aggiorna richiesta PaSendRTV2 per gestione multi-beneficiario]
        L --> M[Genera header paaInviaRT per richiesta corrente]
        M --> N[Genera contenuto OK RT dal sessionData e configura ricevuta]
        N --> O[Invia ricevuta a istituto creditore]
        O -->|Errore invio| P[Aggiungi a coda per retry]
        P --> K
        O --> K
    end
        H --> U
        K --> U

    %% Eccezione separata
    R[Cattura AppException o Exception] -->|AppException| S[Lancia nuovamente AppException]
    R -->|Exception| T[Lancia AppException con errore specifico]
    S --> U
    T --> U
    U(((Fine)))

    %% Collegamento tra flusso principale e eccezione
    main_flow --> R

```

# /receipt/ko

```mermaid
flowchart TD
    subgraph main_flow [Flusso principale]
        A[Inizio: sendKoPaaInviaRtToCreditorInstitution] --> B[Inizializza apiInstance e sessionIdDto]
        B --> C[Recupera dati di configurazione dalla cache]
        C --> D((Itera su ciascun elemento in receipts))
        D -->|Per ogni receipt| E[Imposta sessionId con sessionId, fiscalCode e noticeNumber]
        
        %% Sottoprocesso handleSingleReceiptForPaaInviaRt
        E --> F[Elimina sessionId per bloccare notifiche di pagamento]
        F --> G[Recupera dati da cache e sessione]
        G --> H{Stazione è abilitata su GPD?}
        H -->|Sì| I[Genera report per RT non generabile]
        H -->|No| J[Estrai RPT richiesti dal sessionData]
        J --> K((Itera su ciascun RPT estratto))
        
        %% Sottoprocesso handleSingleRptForSendingPaaInviaRpt
        K --> L[Genera header per paaInviaRT]
        L --> M[Genera contenuto RT per KO e converte in stringa]
        M --> N[Crea payload paaInviaRT con header e RT]
        N --> O[Recupera stazione associata a commonFields.stationId]
        O --> P[Invia ricevuta a istituto creditore]
        P -->|In caso di errore| Q[Aggiungi a coda per retry]
        Q --> K
        P --> K
        I --> D
        K --> D
    end
    Q --> V
    
    %% Gestione delle eccezioni
    main_flow --> |Exception| S[Cattura eccezioni: AppException o Exception]
    S -->|AppException| T[Lancia nuovamente AppException]
    S -->|Exception| U[Lancia nuova AppException con codice di errore]
    T --> V[Fine]
    U --> V
    V(((Fine)))


```