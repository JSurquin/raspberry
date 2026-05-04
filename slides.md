---
theme: seriph
background: https://images.unsplash.com/photo-1518770660439-4636190af475?w=1920&q=80
title: Raspberry Pi Pico — Système Embarqué Temps Réel
info: |
  Présentation technique sur le Raspberry Pi Pico et le microcontrôleur RP2040.
  Développé par Jimmylan Surquin.
class: text-center
transition: slide-left
mdc: true
drawings:
  persist: false
---

# Raspberry Pi Pico

## Système Embarqué Temps Réel

<div class="pt-12">
  <span class="px-4 py-2 rounded-lg bg-white bg-opacity-10 text-sm">
    Jimmylan Surquin — Microcontrôleur RP2040
  </span>
</div>

<div class="abs-br m-6 flex gap-2">
  <a href="https://www.raspberrypi.com/products/raspberry-pi-pico/" target="_blank" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    🔗
  </a>
</div>

---
layout: default
---

# 📋 Sommaire

<div class="grid grid-cols-2 gap-6 mt-8">

<div>

### Théorie
1. Qu'est-ce qu'un Raspberry Pi Pico ?
2. Pico vs PC — la différence fondamentale
3. Spécifications techniques du RP2040
4. Pourquoi utiliser un Pico ?

</div>

<div>

### Implémentation
5. Architecture interne (schéma)
6. Stack technique & outils
7. Boucle principale (flowchart)
8. Lecture capteur & conversion ADC
9. Gestion du temps réel
10. Multi-core & communication
11. Cas concret : thermostat intelligent
12. Contraintes, résultats & améliorations

</div>

</div>

---
layout: image-right
image: https://upload.wikimedia.org/wikipedia/commons/thumb/4/41/Raspberry_Pi_Pico_oblique.jpg/960px-Raspberry_Pi_Pico_oblique.jpg
---

# Qu'est-ce qu'un Raspberry Pi Pico ?

Un **microcontrôleur** ultra compact conçu par la Raspberry Pi Foundation.

<v-clicks>

- **Prix** : ~5€ seulement
- **Taille** : 51mm × 21mm (comme un pouce)
- **Pas d'OS** : exécute ton code directement sur le hardware
- **Temps réel** : réaction quasi instantanée (< 1µs)
- **Programmable** en C/C++ ou MicroPython

</v-clicks>

<div class="mt-4 text-sm opacity-70">
💡 Contrairement à un Raspberry Pi classique, le Pico ne fait tourner ni Linux ni Windows.
</div>

---
layout: default
---

# Pico vs PC — La différence fondamentale

<div class="grid grid-cols-2 gap-8 mt-6">

<div class="p-4 rounded-lg bg-blue-500 bg-opacity-10 border border-blue-500 border-opacity-30">

### 🖥️ PC classique

- Système d'exploitation (Windows, Linux)
- Multitâche → latence imprévisible
- RAM : 8–32 **Go**
- Démarrage : **30+ secondes**
- Consommation : **50–300W**
- Prix : **500€+**

</div>

<div class="p-4 rounded-lg bg-green-500 bg-opacity-10 border border-green-500 border-opacity-30">

### ⚡ Raspberry Pi Pico

- **Aucun OS** — bare metal
- Une seule tâche → temps réel garanti
- RAM : 264 **Ko** (1 million × moins)
- Démarrage : **< 10ms**
- Consommation : **< 0.1W**
- Prix : **~5€**

</div>

</div>

<div class="mt-6 text-center text-sm opacity-70">
👉 Le Pico est fait pour une chose et la faire parfaitement, pas pour tout faire.
</div>

---
layout: default
---

# Spécifications techniques — RP2040

<div class="grid grid-cols-3 gap-4 mt-6">

<div class="text-center p-4 rounded-lg bg-purple-500 bg-opacity-10">
  <div class="text-3xl font-bold text-purple-400">2</div>
  <div class="text-sm mt-1">Cœurs ARM Cortex-M0+</div>
  <div class="text-xs opacity-60">jusqu'à 133 MHz</div>
</div>

<div class="text-center p-4 rounded-lg bg-blue-500 bg-opacity-10">
  <div class="text-3xl font-bold text-blue-400">264 Ko</div>
  <div class="text-sm mt-1">SRAM</div>
  <div class="text-xs opacity-60">mémoire vive embarquée</div>
</div>

<div class="text-center p-4 rounded-lg bg-green-500 bg-opacity-10">
  <div class="text-3xl font-bold text-green-400">2 Mo</div>
  <div class="text-sm mt-1">Flash QSPI</div>
  <div class="text-xs opacity-60">stockage du programme</div>
</div>

<div class="text-center p-4 rounded-lg bg-yellow-500 bg-opacity-10">
  <div class="text-3xl font-bold text-yellow-400">30</div>
  <div class="text-sm mt-1">Broches GPIO</div>
  <div class="text-xs opacity-60">multi-fonction</div>
</div>

<div class="text-center p-4 rounded-lg bg-red-500 bg-opacity-10">
  <div class="text-3xl font-bold text-red-400">3</div>
  <div class="text-sm mt-1">Entrées ADC 12-bit</div>
  <div class="text-xs opacity-60">+ capteur température</div>
</div>

<div class="text-center p-4 rounded-lg bg-cyan-500 bg-opacity-10">
  <div class="text-3xl font-bold text-cyan-400">16</div>
  <div class="text-sm mt-1">Canaux PWM</div>
  <div class="text-xs opacity-60">contrôle moteurs/LED</div>
</div>

</div>

<div class="mt-4 text-xs opacity-60 text-center">
  + USB 1.1 (Host/Device) · 2× SPI · 2× I2C · 2× UART · Horloge précise · Mode basse consommation
</div>

---
layout: default
---

# Pourquoi utiliser un Pico ?

<div class="grid grid-cols-2 gap-6 mt-6">

<div>

### ✅ Avantages clés

<v-clicks>

- **Contrôle précis** du hardware en temps réel
- **Ultra faible consommation** (fonctionne sur pile)
- **Coût dérisoire** (~5€ la carte)
- **Déterministe** : même code = même timing
- **Pas de plantage OS** : pas d'updates, pas de crash Windows

</v-clicks>

</div>

<div>

### 🎯 Cas d'usage concrets

<v-clicks>

- 💡 LED qui réagit à un capteur de lumière
- 🌡️ Thermostat intelligent (température → ventilateur)
- 🚨 Système d'alarme avec détection de mouvement
- 🤖 Contrôle de moteur pas-à-pas
- 📊 Station météo autonome
- 🔊 Générateur de signal audio

</v-clicks>

</div>

</div>

---
layout: default
---

# Architecture interne du RP2040

<div class="flex justify-center mt-2">

```mermaid {scale: 0.72, theme: 'dark'}
block-beta
    columns 5

    block:cores:2
        columns 2
        C0["🔵 Core 0\nARM Cortex-M0+\n133 MHz"]
        C1["🟢 Core 1\nARM Cortex-M0+\n133 MHz"]
    end

    block:mem:2
        columns 1
        SRAM["💾 264 Ko SRAM"]
        FLASH["📀 2 Mo Flash QSPI"]
    end

    USB["🔌 USB 1.1\nHost/Device"]

    block:peripherals:5
        columns 5
        GPIO["GPIO ×30"]
        ADC["ADC 12-bit ×3"]
        PWM["PWM ×16"]
        UART["UART ×2"]
        SPI_I2C["SPI ×2 / I2C ×2"]
    end

    style C0 fill:#3b82f6,color:#fff
    style C1 fill:#22c55e,color:#fff
    style SRAM fill:#8b5cf6,color:#fff
    style FLASH fill:#8b5cf6,color:#fff
    style USB fill:#f59e0b,color:#fff
    style GPIO fill:#6366f1,color:#fff
    style ADC fill:#ef4444,color:#fff
    style PWM fill:#06b6d4,color:#fff
    style UART fill:#84cc16,color:#fff
    style SPI_I2C fill:#f97316,color:#fff
```

</div>

<div class="text-center text-sm mt-2 opacity-70">
  Le RP2040 intègre tout sur une seule puce — pas besoin de composants externes.
</div>

---
layout: default
---

# Stack technique & Outils

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### 🛠️ Langage & SDK

| Élément | Détail |
|---------|--------|
| **Langage** | C (performance maximale) |
| **SDK** | Pico SDK (officiel Raspberry Pi) |
| **Compilateur** | ARM GCC |
| **Build** | CMake |
| **Flash** | Via USB (drag & drop .uf2) |

</div>

<div>

### 📌 Périphériques utilisés

| Périphérique | Rôle |
|-------------|------|
| **GPIO** | Entrées/sorties digitales (LED, boutons) |
| **ADC** | Lecture analogique (capteurs) |
| **PWM** | Contrôle d'intensité (LED, moteurs) |
| **UART** | Communication série (debug) |
| **Timer** | Cadence temps réel |

</div>

</div>

<div class="mt-4 p-3 rounded-lg bg-amber-500 bg-opacity-10 text-sm">
💡 <strong>Workflow</strong> : Écrire le code en C → Compiler avec CMake → Générer un .uf2 → Glisser sur le Pico via USB
</div>

---
layout: default
---

# Boucle principale — Le cœur du système

<div class="grid grid-cols-2 gap-6">

<div>

```mermaid {scale: 0.75, theme: 'dark'}
flowchart TD
    START([🚀 Démarrage]) --> INIT[Initialisation\nGPIO / ADC / Timer]
    INIT --> LOOP{♻️ Boucle infinie}
    LOOP --> READ[📡 Lecture capteur]
    READ --> CONVERT[🔢 Conversion données]
    CONVERT --> PROCESS[🧠 Logique / Décision]
    PROCESS --> ACT[⚡ Action\nLED / Moteur / Relais]
    ACT --> LOOP

    style START fill:#22c55e,color:#fff
    style LOOP fill:#3b82f6,color:#fff
    style READ fill:#8b5cf6,color:#fff
    style CONVERT fill:#f59e0b,color:#fff
    style PROCESS fill:#ef4444,color:#fff
    style ACT fill:#06b6d4,color:#fff
```

</div>

<div class="mt-4">

### Implémentation en C

```c
int main() {
    stdio_init_all();
    adc_init();
    gpio_init(LED_PIN);
    gpio_set_dir(LED_PIN, GPIO_OUT);

    while (true) {
        uint16_t raw = adc_read();
        float voltage = raw * 3.3f / 4096;

        if (voltage > THRESHOLD) {
            gpio_put(LED_PIN, 1);
        } else {
            gpio_put(LED_PIN, 0);
        }

        sleep_ms(100);
    }
}
```

<div class="text-sm mt-2 opacity-70">
👉 Cette boucle tourne en permanence — c'est le principe fondamental de l'embarqué.
</div>

</div>

</div>

---
layout: default
---

# Lecture capteur — ADC (Analog to Digital Converter)

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### Comment ça marche ?

<v-clicks>

1. Le capteur produit un **signal analogique** (tension variable)
2. L'ADC le convertit en **valeur numérique** sur 12 bits
3. Plage : **0 → 4095** (correspondant à 0V → 3.3V)

</v-clicks>

<div class="mt-4">

```c
adc_init();
adc_gpio_init(26);       // GPIO26 = ADC0
adc_select_input(0);     // Sélectionner canal 0

uint16_t raw = adc_read(); // Valeur 0-4095
```

</div>

</div>

<div>

### Pipeline de conversion

```mermaid {scale: 0.8, theme: 'dark'}
flowchart TD
    A["🌡️ Signal analogique\n(ex: capteur temp)"] --> B["⚡ ADC 12-bit\n(GPIO26)"]
    B --> C["📊 Valeur brute\n0 — 4095"]
    C --> D["🔢 Conversion\nraw × 3.3 / 4096"]
    D --> E["📏 Tension\n0.0V — 3.3V"]
    E --> F["🌡️ Formule capteur\n(ex: V × 100 = °C)"]
    F --> G["✅ Valeur réelle\n27.3°C"]

    style A fill:#ef4444,color:#fff
    style B fill:#f59e0b,color:#fff
    style C fill:#8b5cf6,color:#fff
    style D fill:#3b82f6,color:#fff
    style E fill:#06b6d4,color:#fff
    style F fill:#22c55e,color:#fff
    style G fill:#10b981,color:#fff
```

</div>

</div>

---
layout: default
---

# Conversion des données — De brut à exploitable

<div class="mt-4">

### Formule de conversion

```c
float voltage = raw_value * 3.3f / 4096.0f;
float temperature = voltage * 100.0f; // Pour un capteur LM35 : 10mV/°C
```

</div>

<div class="grid grid-cols-3 gap-4 mt-6">

<div class="text-center p-4 rounded-lg bg-red-500 bg-opacity-10">
  <div class="text-2xl font-bold text-red-400">Valeur brute</div>
  <div class="text-4xl font-mono mt-2">2048</div>
  <div class="text-xs opacity-60 mt-1">sortie directe de l'ADC</div>
</div>

<div class="text-center p-4 rounded-lg bg-blue-500 bg-opacity-10">
  <div class="text-2xl font-bold text-blue-400">Tension</div>
  <div class="text-4xl font-mono mt-2">1.65V</div>
  <div class="text-xs opacity-60 mt-1">2048 × 3.3 / 4096</div>
</div>

<div class="text-center p-4 rounded-lg bg-green-500 bg-opacity-10">
  <div class="text-2xl font-bold text-green-400">Température</div>
  <div class="text-4xl font-mono mt-2">27.3°C</div>
  <div class="text-xs opacity-60 mt-1">selon formule du capteur</div>
</div>

</div>

<div class="mt-6 p-3 rounded-lg bg-amber-500 bg-opacity-10 text-sm">
⚠️ <strong>Précision</strong> : L'ADC 12-bit offre une résolution de 3.3V / 4096 ≈ <strong>0.8mV</strong> par pas. Suffisant pour la plupart des capteurs.
</div>

---
layout: default
---

# Gestion du temps réel

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

### Le problème de `sleep_ms()`

```c
// ❌ Bloquant — tout s'arrête pendant 100ms
while (true) {
    read_sensor();
    sleep_ms(100);
}
```

### La solution : Timers matériels

```c
// ✅ Non-bloquant — le CPU reste libre
struct repeating_timer timer;

bool callback(struct repeating_timer *t) {
    read_sensor();
    process_data();
    return true; // Continuer le timer
}

add_repeating_timer_ms(100, callback, NULL, &timer);
```

</div>

<div>

```mermaid {scale: 0.7, theme: 'dark'}
sequenceDiagram
    participant Timer as ⏱️ Timer Hardware
    participant CPU as 🧠 CPU
    participant Sensor as 📡 Capteur
    participant LED as 💡 Action

    Note over Timer: Chaque 100ms
    loop Toutes les 100ms
        Timer->>CPU: Interruption !
        CPU->>Sensor: adc_read()
        Sensor-->>CPU: valeur brute
        CPU->>CPU: Conversion & logique
        alt Seuil dépassé
            CPU->>LED: gpio_put(1)
        else Normal
            CPU->>LED: gpio_put(0)
        end
    end
    Note over CPU: Libre entre les interruptions
```

</div>

</div>

<div class="text-sm mt-2 opacity-70">
🎯 <strong>Analogie</strong> : Le timer est comme un métronome — il garantit un rythme constant sans bloquer le musicien.
</div>

---
layout: default
---

# Multi-core — Deux cerveaux en parallèle

<div class="grid grid-cols-2 gap-6 mt-2">

<div>

```mermaid {scale: 0.7, theme: 'dark'}
flowchart TB
    subgraph core0["🔵 Core 0 — Logique métier"]
        A0[Recevoir données] --> B0[Analyser / Décider]
        B0 --> C0[Exécuter action]
        C0 --> D0[Logger / Debug]
    end

    subgraph core1["🟢 Core 1 — Acquisition"]
        A1[Lire capteur] --> B1[Filtrer le bruit]
        B1 --> C1[Envoyer via FIFO]
    end

    subgraph fifo["📬 FIFO (File de messages)"]
        F[Buffer inter-core]
    end

    C1 --> F
    F --> A0

    style core0 fill:#1e3a5f,color:#fff
    style core1 fill:#1a3d2e,color:#fff
    style fifo fill:#4a3520,color:#fff
```

</div>

<div class="mt-2">

### Lancement du Core 1

```c
void core1_entry() {
    while (true) {
        uint16_t data = adc_read();
        // Filtrage du signal
        data = (data + last_data) / 2;
        last_data = data;
        // Envoyer au Core 0 via FIFO
        multicore_fifo_push_blocking(data);
    }
}

int main() {
    // Lancer le Core 1
    multicore_launch_core1(core1_entry);

    while (true) {
        // Core 0 : recevoir et traiter
        uint32_t data =
            multicore_fifo_pop_blocking();
        process_and_act(data);
    }
}
```

</div>

</div>

<div class="text-sm mt-1 opacity-70">
⚡ <strong>Gain</strong> : Le Core 1 lit les capteurs en continu pendant que le Core 0 prend les décisions — zéro temps perdu.
</div>

---
layout: default
---

# Cas concret — Thermostat intelligent

```mermaid {scale: 0.65, theme: 'dark'}
sequenceDiagram
    participant User as 👤 Utilisateur
    participant Pico as 🧠 Pico (Core 0)
    participant ADC as ⚡ ADC
    participant Sensor as 🌡️ Capteur LM35
    participant Fan as 🌀 Ventilateur
    participant UART as 📺 Moniteur série

    User->>Pico: Branche le Pico (USB)
    Pico->>Pico: Initialisation (GPIO, ADC, Timer)
    Pico->>UART: "Thermostat démarré"

    loop Toutes les 100ms (Timer)
        Pico->>ADC: adc_select_input(0)
        ADC->>Sensor: Lecture tension
        Sensor-->>ADC: Signal analogique
        ADC-->>Pico: raw = 2048
        Pico->>Pico: temp = raw × 3.3 / 4096 × 100
        Pico->>UART: "Temp: 27.3°C"

        alt temp > 30°C
            Pico->>Fan: gpio_put(FAN_PIN, 1) 🟢
            Pico->>UART: "Ventilateur ON"
        else temp ≤ 30°C
            Pico->>Fan: gpio_put(FAN_PIN, 0) 🔴
            Pico->>UART: "Ventilateur OFF"
        end
    end
```

---
layout: default
---

# Communication & Debug — UART via USB

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Envoyer des logs au PC

```c
#include "pico/stdlib.h"
#include <stdio.h>

int main() {
    stdio_init_all(); // Active l'USB/UART

    while (true) {
        uint16_t val = adc_read();
        float temp = val * 3.3f / 4096 * 100;

        printf("ADC: %d | Temp: %.1f°C\n",
               val, temp);

        sleep_ms(500);
    }
}
```

</div>

<div>

### Sortie sur le terminal PC

```
ADC: 2048 | Temp: 27.3°C
ADC: 2051 | Temp: 27.5°C
ADC: 2100 | Temp: 28.2°C
ADC: 2340 | Temp: 31.5°C  ← Seuil !
ADC: 2338 | Temp: 31.4°C
```

<div class="mt-4 p-3 rounded-lg bg-green-500 bg-opacity-10 text-sm">

### 🔧 Outils de debug

- **minicom** / **PuTTY** : moniteur série
- **printf()** : envoi de logs via USB
- **LED intégrée** : indicateur visuel rapide
- **GPIO toggle** : mesure timing à l'oscilloscope

</div>

</div>

</div>

---
layout: default
---

# Contraintes & Limites du Pico

<div class="grid grid-cols-2 gap-6 mt-6">

<div>

### ⚠️ Contraintes matérielles

<div class="space-y-3">
<div class="p-3 rounded bg-red-500 bg-opacity-10">
  <strong>264 Ko de RAM</strong><br>
  <span class="text-sm opacity-70">→ Pas de gros buffers, chaque octet compte</span>
</div>
<div class="p-3 rounded bg-red-500 bg-opacity-10">
  <strong>Pas de debugger intégré</strong><br>
  <span class="text-sm opacity-70">→ Debug via printf ou SWD externe</span>
</div>
<div class="p-3 rounded bg-red-500 bg-opacity-10">
  <strong>ADC 12-bit seulement</strong><br>
  <span class="text-sm opacity-70">→ Précision limitée pour certains capteurs</span>
</div>
</div>

</div>

<div>

### ⏱️ Contraintes logicielles

<div class="space-y-3">
<div class="p-3 rounded bg-amber-500 bg-opacity-10">
  <strong>Timing critique</strong><br>
  <span class="text-sm opacity-70">→ Une boucle trop lente = perte de données</span>
</div>
<div class="p-3 rounded bg-amber-500 bg-opacity-10">
  <strong>Pas de système de fichiers</strong><br>
  <span class="text-sm opacity-70">→ Impossible de sauvegarder sur disque</span>
</div>
<div class="p-3 rounded bg-amber-500 bg-opacity-10">
  <strong>Pas de réseau (Pico standard)</strong><br>
  <span class="text-sm opacity-70">→ Nécessite un Pico W pour le WiFi</span>
</div>
</div>

</div>

</div>

<div class="mt-4 text-center text-sm opacity-70">
💡 Ces contraintes ne sont pas des défauts — elles imposent un code efficace et minimaliste.
</div>

---
layout: default
---

# Résultat final

<div class="grid grid-cols-3 gap-6 mt-8">

<div class="text-center p-6 rounded-lg bg-green-500 bg-opacity-10 border border-green-500 border-opacity-30">
  <div class="text-4xl mb-3">⚡</div>
  <div class="text-xl font-bold text-green-400">Ultra réactif</div>
  <div class="text-sm mt-2 opacity-70">Réponse en microsecondes, exécution déterministe à chaque cycle</div>
</div>

<div class="text-center p-6 rounded-lg bg-blue-500 bg-opacity-10 border border-blue-500 border-opacity-30">
  <div class="text-4xl mb-3">🔒</div>
  <div class="text-xl font-bold text-blue-400">Fiable</div>
  <div class="text-sm mt-2 opacity-70">Pas d'OS = pas de crash, pas d'update, pas de latence imprévue</div>
</div>

<div class="text-center p-6 rounded-lg bg-purple-500 bg-opacity-10 border border-purple-500 border-opacity-30">
  <div class="text-4xl mb-3">💰</div>
  <div class="text-xl font-bold text-purple-400">Économique</div>
  <div class="text-sm mt-2 opacity-70">~5€ la carte, < 0.1W de consommation, autonome sur pile</div>
</div>

</div>

<div class="mt-8 text-center">

### Parfait pour :

**IoT** · **Automatisation** · **Prototypage rapide** · **Systèmes embarqués** · **Domotique**

</div>

---
layout: default
---

# Améliorations possibles

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### 🌐 Connectivité

```mermaid {scale: 0.65, theme: 'dark'}
flowchart LR
    Pico["🧠 Pico W"] -->|WiFi| Server["☁️ Serveur"]
    Server --> DB["🗄️ Base de données"]
    DB --> Dashboard["📊 Dashboard web"]
    Dashboard --> User["👤 Utilisateur"]

    style Pico fill:#22c55e,color:#fff
    style Server fill:#3b82f6,color:#fff
    style DB fill:#8b5cf6,color:#fff
    style Dashboard fill:#f59e0b,color:#fff
    style User fill:#ef4444,color:#fff
```

</div>

<div>

### 🚀 Évolutions envisagées

<v-clicks>

- **Pico W** : ajout WiFi + Bluetooth
- **Envoi de données** vers un serveur (MQTT/HTTP)
- **Dashboard temps réel** (Grafana, Next.js)
- **Alertes automatiques** (email, SMS, push)
- **Capteurs multiples** (humidité, pression, CO₂)
- **Machine learning** embarqué (TinyML)

</v-clicks>

</div>

</div>

---
layout: image-right
image: https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Raspberry_Pi_Pico_top.jpg/1280px-Raspberry_Pi_Pico_top.jpg
class: text-center
---

# Merci !

## Des questions ?

<div class="mt-8">

<div class="p-4 rounded-lg bg-white bg-opacity-5">

📧 **Jimmylan Surquin**

🔗 [raspberrypi.com/pico](https://www.raspberrypi.com/products/raspberry-pi-pico/)

📚 [Pico SDK Documentation](https://www.raspberrypi.com/documentation/pico-sdk/)

</div>

</div>
