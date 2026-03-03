# Projet 05 — Firmware BMS (Battery Management System) simplifié

## Contexte

Tu développes le firmware d'un **Battery Management System** simplifié pour un pack Li-Ion 4S (4 cellules en série).
Les BMS sont au cœur de la mobilité électrique (véhicules, trottinettes, drones, stockage énergie).
Ce projet démontre la maîtrise des machines à états, du traitement ADC différentiel, et de la sécurité embarquée.

**Cible matérielle** : STM32F411 — ADC1 (4 canaux), GPIO (protection FETs), UART2 (monitoring)  
**Environnement** : `#![no_std]` `#![no_main]`  
**Pack batterie simulé** : 4 cellules Li-Ion 3.0V–4.2V, 2600 mAh

---

## Objectifs du projet

1. Implémenter la **lecture ADC multi-canal** : tension de chaque cellule (mesure différentielle)
2. Implémenter la **machine à états BMS** : IDLE → CHARGING → DISCHARGING → FAULT → RECOVERY
3. Implémenter les **algorithmes de protection** : overvoltage, undervoltage, overtemperature, overcurrent
4. Implémenter un **SOC estimator** (State of Charge) par intégration coulombique (Coulomb Counting)
5. Implémenter un **Cell Balancer** passif : activation des résistances de shunt sur les cellules surchargées
6. Diffuser les données de monitoring via **UART** au format JSON-like (sans serde)

---

## Spécifications techniques

### Machine à états

```rust
#[derive(defmt::Format, PartialEq, Clone, Copy)]
pub enum BmsState {
    Idle,
    Charging,
    Discharging,
    CellBalancing,
    Fault(FaultCode),
    Recovery,
}

#[derive(defmt::Format, PartialEq, Clone, Copy)]
pub enum FaultCode {
    Overvoltage(u8),        // numéro de cellule
    Undervoltage(u8),
    Overtemperature,
    Overcurrent,
    CommunicationError,
}
```

### Seuils de protection Li-Ion

```rust
pub struct BmsThresholds {
    pub cell_max_v:     u16,    // 4200 mV
    pub cell_min_v:     u16,    // 2800 mV
    pub cell_balance_v: u16,    // 4150 mV (seuil balancing)
    pub balance_delta:  u16,    // 30 mV  (écart maxi entre cellules)
    pub max_temp_c:     i16,    // 60°C
    pub max_current_ma: u16,    // 5000 mA
}
```

### Coulomb Counting SOC

```
SOC(t) = SOC(t-1) + (I(t) × Δt) / Q_nominal × 100
```

- `Q_nominal` = 2600 mAh = 9 360 000 mAs
- `I(t)` lu via shunt résistance + ADC (résolution 12 bits)
- `Δt` = période d'échantillonnage (100 ms)

### Format de monitoring UART

```
BMS|STATE:DISCHARGING|CELLS:4150,4120,4130,4140|SOC:87|TEMP:28|I:-1250|FAULT:NONE\r\n
```

---

## Livrables attendus

- [ ] `adc.rs` : lecture ADC 4 canaux en mode scan continu
- [ ] `bms_state.rs` : machine à états complète avec transitions documentées
- [ ] `protection.rs` : vérification de tous les seuils, déclenchement FET
- [ ] `soc.rs` : estimateur SOC par Coulomb Counting
- [ ] `balancer.rs` : algorithme de balancing passif
- [ ] `monitor.rs` : sérialisation UART sans alloc
- [ ] Tests unitaires des transitions d'états (entrée/sortie FAULT)
- [ ] Diagramme d'états (ASCII ou Mermaid) dans le README

---

## Critères de qualité

- Toutes les transitions d'état loguées via `defmt`
- Aucune condition de course sur les lectures ADC (DMA ou polling atomique)
- Les seuils modifiables via constantes sans recompiler le cœur du BMS
- Simulation possible sur PC (stub ADC retournant des valeurs fixes) pour les tests
- `cargo clippy -- -D warnings` : zéro warning

---

## Extension optionnelle

- Implémenter un **Kalman Filter** simple pour améliorer l'estimation SOC
- Ajouter un protocole de communication **SMBus** (I2C applicatif standard pour batteries)
- Logger les événements FAULT en flash non volatile avec horodatage
