# MK2 – Atlante

![MK2 – Atlante](Progettazione%20meccanica/Assieme.png)

> **Progetto in corso.**

Questo repository contiene la documentazione e i file relativi al secondo progetto del club Nexus Robotics: una piattaforma robotica capace di mantenere in equilibrio una pallina metallica su un piano touch e di muoverla secondo pattern richiesti, tramite un controllo PID.

Il nome richiama il titano Atlante, che sorregge il mondo sulle spalle: come lui, la piattaforma tiene in equilibrio una sfera.

**Anno:** 2026 · **Progetto precedente:** [MK1 – Arianna di Creta](LINK_MK1)


## Funzionamento

Il robot è composto da un piatto touch resistivo rettangolare, sul quale rotola liberamente una pallina metallica, sostenuto da tre bracci mossi da altrettanti servomotori posti alla base. Il piatto touch rileva in tempo reale la posizione (x, y) della pallina; un Raspberry Pi legge questa posizione e, tramite un algoritmo PID, calcola l'inclinazione da dare al piatto muovendo i tre servomotori (pilotati tramite driver PCA9685), in modo da mantenere la pallina in equilibrio al centro oppure farle seguire un percorso impostato via software.

## Struttura del repository

- **`Progettazione meccanica/`** – Progetto Fusion 360 dell'assieme completo (`Assieme.f3z`, `Assieme.stl`) e immagine di anteprima (`Assieme.png`)
- **`Programmazione/`** – Codice Python del controllo PID e della gestione dei servomotori *(in sviluppo)*
  - **`Test/`** – Controller e monitor con simulazione 3D, da testare sul robot (vedere `mk2_monitor_README.md`)
- **`Teoria/`** – Calcoli di cinematica inversa della piattaforma

## Componenti principali

- Raspberry Pi 5 (o 4)
- 3 servomotori da almeno 17 kg·cm
- Driver servo PCA9685
- Pannello touch resistivo (interfaccia USB)
- 3 snodi rod end ball joint
- Pallina metallica da 50 g
- Alimentatore 5V dedicato ai servomotori
- Parti stampate in 3D (PLA)

Per l'elenco completo, con quantità e costi, vedere la [documentazione](Documentazione.md#3-componenti).

## Documentazione

La documentazione su progettazione meccanica, assemblaggio, software e attivazione è in [Documentazione.md](Documentazione.md). *Alcune sezioni (calibrazione, setup del software, interfaccia) sono ancora da completare.*

## Licenza

Distribuito con licenza MIT. Vedere il file [LICENSE](LICENSE).