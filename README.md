Progetto di Information Visualization 2026/2027
Nicholas Franco Grimaldi, Antonio Prisco



Proposta di Progetto Information Visualization 2026/2027 

Gruppo: Nicholas Franco Grimaldi 09702, Antonio Prisco 23502 

Tema 3: Traffic simulation (SUMO + Unity + ML-Agents) 

Titolo: Crash Rewind 

1\. Obiettivo del progetto 

Il progetto consiste nello sviluppo di un'applicazione interattiva 3D in Unity per 

l'analisi visuale di un incidente stradale su un incrocio urbano reale, importato 

da OpenStreetMap e simulato a livello microscopico (quindi simulando ogni 

veicolo individualmente con le sue interazioni) con SUMO. L'obiettivo è 

rispondere a due domande: cosa ha causato l'impatto (ricostruzione multi

prospettiva della dinamica) e se l'incidente fosse evitabile o mitigabile 

attraverso un agente di Reinforcement Learning addestrato con ML-Agents a 

eseguire manovre difensive nelle stesse condizioni di traffico. 

2\. Funzionalità principali e Visualizzazione 

L'applicazione combinerà strumenti di ispezione forense ed esplorazione di 

scenari “what-if”: 

● Replay multi-prospettiva e timeline: controllo temporale della scena 

(play, pausa, slow-motion e scrubbing) con vari punti di vista (drone, 

ortografica dall'alto, veicolo coinvolto e veicolo che causa l’incidente). 

● Confronto diretto con Ghost Car AI: sovrapposizione in tempo reale 

tra il veicolo originale (che segue la traiettoria dell'incidente simulata in 

SUMO) e una Ghost Car semitrasparente controllata dalla policy 

addestrata con ML-Agents, così da rendere immediatamente leggibile la 

differenza nelle scelte di frenata e sterzata. 

● Overlay di Information Visualization 3D: visualizzazione spaziale di 

grandezze normalmente invisibili, tra cui coni di frenata proiettati 

sull'asfalto, raggi di percezione del veicolo colorati in base al Time-To

Collision (TTC), scie di traiettoria codificate per intensità di 

decelerazione e marcatori del punto di reazione. 

● Pannello What-If interattivo: modifica di parametri chiave dello 

scenario tramite preset (velocità iniziale, densità del traffico, aderenza 

dell'asfalto asciutto/bagnato, ritardo di reazione) per osservare come 

varia l'esito dell'impatto e il comportamento dell'agente. 

3\. Tecnologie e architettura previste 

● OpenStreetMap \& SUMO 1.27: estrazione della geometria di un 

incrocio reale e simulazione realistica del traffico circostante e della 

dinamica dell'incidente. 

● Python + TraCI: interfaccia di controllo e comunicazione per generare 

varianti di scenario, innescare l'anomalia di guida e trasmettere gli stati 

dei veicoli verso Unity. 

● Unity 6: ambiente di visualizzazione 3D, interfaccia utente per il 

controllo della timeline e dei parametri what-if, e rendering degli overlay 

informativi. 

● ML-Agents 4.0 (PPO): addestramento di un agente che controlla la 

Ghost Car bilanciando sicurezza e avanzamento normale nel traffico; a 

fine training il modello esportato in formato ONNX verrà eseguito in 

inferenza direttamente dentro Unity. 

4\. Valutazione quantitativa 

Per supportare la demo con evidenze numeriche, l'agente verrà valutato su un 

set di scenari di test variati (includendo anche episodi di traffico regolare 

senza infrazioni per misurare i falsi positivi), confrontando tre configurazioni: 

1\. Traiettoria originale (nessuna manovra difensiva). 

2\. Baseline euristica (frenata automatica d'emergenza basata su soglia 

fissa di TTC). 

3\. Pilota Difensivo AI (policy PPO addestrata con ML-Agents). 

Le metriche principali includeranno: percentuale di collisioni evitate, velocità 

residua d'impatto nei casi inevitabili, TTC minimo medio, tasso di interventi 

impropri su traffico normale (falsi positivi) e mappe di sintesi (heatmap what-if) 

che individuano il limite oltre il quale la collisione diventa fisicamente 

inevitabile.

