Welcome to the pagopa-wisp-converter wiki!

# /payments
```mermaid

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
        J --> K((Inizio iterazione RPT))
        
        %% Iterazione e invio RPT per ciascun elemento
        K --> L[Clona e aggiorna richiesta PaSendRTV2 per gestione multi-beneficiario]
        L --> M[Genera header paaInviaRT per richiesta corrente]
        M --> N[Genera contenuto OK RT dal sessionData e configura ricevuta]
        N --> O[Invia ricevuta a istituto creditore]
        
        %% Gestione errori di invio
        O -->|Errore invio| P[Aggiungi a coda per retry]
        P --> K
        O --> K
        K --> U(((Fine iterazione RPT)))
    end
        H --> U

    %% Eccezione separata
    R[Cattura AppException o Exception] -->|AppException| S[Lancia nuovamente AppException]
    R -->|Exception| T[Lancia AppException con errore specifico]
    S --> V
    T --> V
    V(((Errore)))

    %% Collegamento tra flusso principale e eccezione
    main_flow --> R
    U --> V



```