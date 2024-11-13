Welcome to the pagopa-wisp-converter wiki!

# /receipt/ko

```mermaid
flowchart TD
    A[Inizio: sendKoPaaInviaRtToCreditorInstitution] --> B[Inizializza apiInstance e sessionIdDto]
    B --> C[Recupera dati di configurazione dalla cache]
    C --> D{Itera su ciascun elemento in receipts}
    D -->|Per ogni receipt| E[Imposta sessionId con sessionId, fiscalCode e noticeNumber]
    
    %% Sottoprocesso handleSingleReceiptForPaaInviaRt
    E --> F[Elimina sessionId per bloccare notifiche di pagamento]
    F --> G[Recupera dati da cache e sessione]
    G --> H{Stazione è abilitata su GPD?}
    H -->|Sì| I[Genera report per RT non generabile]
    H -->|No| J[Estrai RPT richiesti dal sessionData]
    J --> K[Itera su ciascun RPT estratto]
    
    %% Sottoprocesso handleSingleRptForSendingPaaInviaRpt
    K --> L[Genera header per paaInviaRT]
    L --> M[Genera contenuto RT per KO e converte in stringa]
    M --> N[Crea payload paaInviaRT con header e RT]
    N --> O[Recupera stazione associata a commonFields.stationId]
    O --> P[Invia ricevuta a istituto creditore]
    P -->|In caso di errore| Q[Aggiungi a coda per retry]
    Q --> K
    P --> K
    I --> R[Fine sottoprocesso handleSingleReceiptForPaaInviaRt]
    K --> R
    R --> D
    
    %% Gestione delle eccezioni
    D --> S[Cattura eccezioni: AppException o Exception]
    S -->|AppException| T[Lancia nuovamente AppException]
    S -->|Exception| U[Lancia nuova AppException con codice di errore]
    T --> V[Fine]
    U --> V
    V[Fine]

```