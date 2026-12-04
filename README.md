# Arduino DHT22 Sensor Project

Progetto Arduino per la lettura dei dati di **temperatura** e **umidità** da un sensore DHT22, con output in formato **JSON**.

## 📋 Descrizione

Questo progetto utilizza:
- **Arduino Mega 2560** come microcontrollore
- **Sensore DHT22** (AM2302) per misurare temperatura e umidità
- **Libreria ArduinoJson** per generare l'output JSON
- **PlatformIO** come IDE di sviluppo

Il programma legge continuamente i dati dal sensore DHT22 e li trasmette sulla seriale in formato JSON, con indicazione dello stato di ogni lettura (ok/errore).

---

## 🔌 Collegamento Hardware

### Sensore DHT22 → Arduino Mega 2560

| DHT22 | Arduino Mega |
|-------|--------------|
| VCC   | 5V           |
| GND   | GND          |
| DATA  | Pin 2        |

**Nota:** Aggiungere un condensatore da 100nF tra VCC e GND il più vicino possibile al sensore.

---

## 📦 Librerie Richieste

Il progetto richiede le seguenti librerie Arduino (già configurate in `platformio.ini`):

- **DHT Sensor Library** - Lettura sensore DHT22
  - https://github.com/adafruit/DHT-sensor-library
  
- **Adafruit Unified Sensor Lib** - Libreria unificata sensori
  - https://github.com/adafruit/Adafruit_Sensor
  
- **ArduinoJson** - Gestione JSON
  - https://github.com/bblanchon/ArduinoJson

---

## 🚀 Utilizzo

### 1. Setup Iniziale

Alla accensione, il programma:
- Inizializza la comunicazione seriale a **115200 baud**
- Legge le caratteristiche del sensore DHT22
- Stampa informazioni sulle specifiche del sensore

```
DHTxx Unified Sensor Example
------------------------------------
Temperature Sensor
Sensor Type: DHT 22
Driver Ver:  1
Unique ID:   28
Max Value:   80.00°C
Min Value:   -40.00°C
Resolution:  0.10°C
------------------------------------
Humidity Sensor
Sensor Type: DHT 22
Driver Ver:  1
Unique ID:   29
Max Value:   100.00%
Min Value:   0.00%
Resolution:  0.10%
------------------------------------
```

### 2. Lettura dei Dati

Dopo il setup, il programma entra in loop continuamente legge i dati dal sensore e li invia sulla seriale in formato JSON.

**Intervallo di lettura:** Determinato automaticamente dal sensore (tipicamente 2 secondi)

---

## 📊 Formato Output JSON

### Struttura

Il programma invia una stringa JSON con la seguente struttura:

```json
{
  "serra": {
    "temperatura": {
      "stato": "ok",
      "valore": 25.50
    },
    "umidita": {
      "stato": "ok",
      "valore": 48.12
    }
  }
}
```

### Descrizione dei Campi

| Campo | Tipo | Valori Possibili | Descrizione |
|-------|------|------------------|-------------|
| `serra.temperatura.stato` | string | `"ok"` / `"errore"` | Stato della lettura temperatura |
| `serra.temperatura.valore` | float | -40.0 a 80.0 | Temperatura in °C (0.0 se errore) |
| `serra.umidita.stato` | string | `"ok"` / `"errore"` | Stato della lettura umidità |
| `serra.umidita.valore` | float | 0.0 a 100.0 | Umidità relativa in % (0.0 se errore) |

### Esempi di Output

#### ✅ Lettura Corretta
```json
{"serra":{"temperatura":{"stato":"ok","valore":23.80},"umidita":{"stato":"ok","valore":55.20}}}
```

#### ⚠️ Errore di Lettura Temperatura
```json
{"serra":{"temperatura":{"stato":"errore","valore":0.0},"umidita":{"stato":"ok","valore":52.00}}}
```

#### ❌ Errore di Lettura Entrambi
```json
{"serra":{"temperatura":{"stato":"errore","valore":0.0},"umidita":{"stato":"errore","valore":0.0}}}
```

---

## 🔧 Configurazione

### Modifica del Pin del Sensore

Nel file `src/main.cpp`, modifica questa riga:

```cpp
#define DHTPIN 2 // Digital pin connected to the DHT sensor
```

Cambia il numero del pin secondo il collegamento hardware.

### Selezione del Tipo di Sensore

Nel file `src/main.cpp`, decommentare il tipo di sensore utilizzato:

```cpp
// #define DHTTYPE    DHT11     // DHT 11
#define DHTTYPE DHT22 // DHT 22 (AM2302) ← Attualmente usato
// #define DHTTYPE    DHT21     // DHT 21 (AM2301)
```

### Modifica della Velocità Seriale

Attualmente configurata a **115200 baud**. Per modificarla, cambia nel `setup()`:

```cpp
Serial.begin(115200); // Cambia questo valore
```

---

## 📡 Comunicazione Seriale

### Parametri

- **Velocità:** 115200 baud
- **Data Bits:** 8
- **Stop Bits:** 1
- **Parity:** None
- **Flow Control:** None

### Monitoraggio

#### Con PlatformIO
```bash
pio device monitor --baud 115200
```

#### Con Serial Monitor Generico
Connettiti alla porta seriale di Arduino Mega a 115200 baud.

#### Con Python (pySerial)
```python
import serial
import json

ser = serial.Serial('/dev/ttyUSB0', 115200)  # Adatta la porta

while True:
    line = ser.readline().decode('utf-8').strip()
    if line:
        data = json.loads(line)
        print(f"Temp: {data['serra']['temperatura']['valore']}°C")
        print(f"Umidità: {data['serra']['umidita']['valore']}%")
```

---

## ⚡ Gestione Errori

### Errore "Error reading temperature!"

**Cause Possibili:**
- Sensore non collegato o collegamento instabile
- Pin DATA non corretto
- Tempo di lettura insufficiente tra le misurazioni
- Sensore malfunzionante

**Soluzione:**
1. Verifica il collegamento del sensore
2. Verifica che il pin DATA sia configurato correttamente
3. Aggiungi un condensatore di stabilizzazione
4. Prova con un delay più lungo tra le letture

### Errore "Error reading humidity!"

Stesse cause e soluzioni della temperatura.

---

## 🧠 Logica del Programma

```
1. SETUP
   ├─ Inizializza Serial a 115200 baud
   ├─ Inizializza DHT22
   ├─ Legge specifiche del sensore
   └─ Imposta il delay minimo tra letture

2. LOOP (Continuo)
   ├─ Attesa delay
   ├─ Crea oggetto JSON "serra"
   ├─ Legge temperatura
   │  ├─ Se OK: stato="ok", valore=temperatura
   │  └─ Se errore: stato="errore", valore=0.0
   ├─ Legge umidità
   │  ├─ Se OK: stato="ok", valore=umidità
   │  └─ Se errore: stato="errore", valore=0.0
   └─ Serializza JSON e invia sulla seriale
```

---

## 📚 Librerie Utilizzate

### DHT Sensor Library (Adafruit)
Fornisce le classi `DHT_Unified` e i metodi per leggere i sensori DHT.

### Adafruit Unified Sensor
Libreria di base per tutti i sensori Adafruit unificati.

### ArduinoJson
Consente di creare, manipolare e serializzare documenti JSON in memoria limitata.

---

## 🐛 Troubleshooting

| Problema | Causa | Soluzione |
|----------|-------|-----------|
| Nessun output seriale | Velocità seriale errata | Imposta 115200 baud |
| JSON malformato | Errore di memoria | Aumenta la dimensione di `DynamicJsonDocument` |
| Letture sempre "errore" | Sensore non collegato | Verifica i collegamenti |
| Dati inconsistenti | Sensore sporco | Pulisci delicatamente il sensore |
| Tempo di lettura lento | Delay insufficiente | Aspetta almeno 2 secondi tra letture |

---

## 📝 Modifica Struttura JSON

Puoi facilmente personalizzare la struttura JSON modificando il codice nel `loop()`:

**Esempio: Aggiungere timestamp**
```cpp
JsonObject serra = doc.createNestedObject("serra");
doc["timestamp"] = millis();
// ... resto del codice
```

**Esempio: Aggiungere sensore pressione**
```cpp
JsonObject pressione = serra.createNestedObject("pressione");
pressione["stato"] = "ok";
pressione["valore"] = 1013.25;
```

---

## 📄 Licenza

Questo progetto utilizza librerie con le seguenti licenze:
- **DHT Sensor Library:** MIT License
- **Adafruit Unified Sensor:** Apache License 2.0
- **ArduinoJson:** MIT License

---

## 🔗 Risorse Utili

- [DHT Sensor Guide](https://learn.adafruit.com/dht/overview)
- [ArduinoJson Documentazione](https://arduinojson.org/)
- [PlatformIO Documentation](https://docs.platformio.org/)

---

## ✨ Note Finali

- Il progetto è ottimizzato per memoria limitata (Arduino Mega)
- La dimensione del `DynamicJsonDocument` è di 300 byte (regolabile se necessario)
- Tutti i dati sono trasmessi sulla seriale in tempo reale
- Non è richiesta connessione WiFi o Internet

---

**Autore:** damoreluc  
**Data:** 2026  
**Versione:** 1.0
