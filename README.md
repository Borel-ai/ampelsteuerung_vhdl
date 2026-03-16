# 🚦 Ampelsteuerung in VHDL  
Laboraufgabe 2 – REDIG (Hochschule Bremen)

## 📌 Übersicht
Dieses Projekt implementiert eine digitale Ampelsteuerung in VHDL.  
Die Schaltung basiert auf der Zustandsübergangsfunktion und Ausgabefunktion aus Laboraufgabe 1 und wurde in ein vollständiges VHDL‑Design überführt.  
Die Ampel steuert zwei Straßen (Wasserallee und Uferstraße) und wird über ein entprelltes Taktsignal weitergeschaltet.


## 🧠 Funktionsbeschreibung

### 🔹 Zustandsautomat
- Implementiert als Aufzählungstyp `ampelFarbe`
- Zustandsübergangsfunktion in eigenem Prozess
- Ausgabefunktion in separatem Prozess
- Flipflops werden durch VHDL‑Signale realisiert

### 🔹 Ein- und Ausgänge
- `clk_i` – Taktsignal (entprellt, aus systemLabor2.vhd)
- `reset_i` – synchroner Reset
- `schritt_i` – Handtakt (entprellt)
- `auto_i` – Magnetsensor (Autoanforderung)
- Ausgänge:  
  - `rotW_o`, `gelbW_o`, `gruenW_o` (Wasserallee)  
  - `rotU_o`, `gelbU_o`, `gruenU_o` (Uferstraße)

---

## 🔌 Pin‑Mapping (Basys3)

| Signal | FPGA‑Pin | Beschreibung |
|--------|----------|--------------|
| Grün Wasserallee | A15 | LED |
| Gelb Wasserallee | A17 | LED |
| Rot Wasserallee | C16 | LED |
| Grün Uferstraße | L17 | LED |
| Gelb Uferstraße | M19 | LED |
| Rot Uferstraße | R18 | LED |
| schritt_i | C15 | Takttaster |
| auto_i | P17 | Magnetsensor |
| reset_i | W19 | Reset |
| sysClk_i | W5 | 100‑MHz‑Systemtakt |

---

## 🧪 Tests

### 🔹 Modultest (Simulation)
- Testbench aus Aufgabe 1 wiederverwendet
- Anpassung: Taktsignal heißt jetzt `clk_i`
- Simulation in Vivado durchgeführt
- Ergebnis: abgehakte Testfolge oder TB‑Ausgabe in der Tcl‑Konsole

### 🔹 Integrationstest (Hardware)
- Schaltung auf Basys3 programmiert
- Funktionstest mit realem Ampelmodell
- Testprotokoll vollständig ausgefüllt


