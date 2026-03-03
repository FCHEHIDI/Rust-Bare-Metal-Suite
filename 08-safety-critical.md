# Projet 08 — Firmware Safety-Critical avec preuves formelles (Rust + Kani)

## Contexte

Tu développes un firmware embarqué pour un système de **contrôle de sécurité fonctionnelle**
(niveau SIL-2 / ASIL-B) en Rust no_std, avec verification formelle par **Kani** (model checker de AWS).  
Ce projet combine le développement firmware Rust avec les pratiques de l'industrie critique :
aéronautique (DO-178C), automobile (ISO 26262), médical (IEC 62304).

**Cas d'usage** : Système de surveillance de pression de sécurité (SPS) pour réacteur chimique  
**Cible** : STM32F411 — ADC (capteur pression), GPIO (valve sécurité), UART (supervision)  
**Environnement** : `#![no_std]` `#![no_main]`  
**Outils de vérification** : Kani, Prusti (optionnel), MIRI (UB detection)

---

## Objectifs du projet

1. Concevoir un **système de surveillance** avec machine à états typée et transitions prouvées
2. Implémenter les **invariants de sécurité** comme propriétés vérifiables par Kani
3. Prouver l'**absence de dépassement d'entier** sur tous les calculs de pression
4. Prouver l'**absence de panique** (no `unwrap`, no slice OOB) vérifiée formellement
5. Implémenter un **dual-channel monitoring** : deux capteurs indépendants + voteur 2oo2
6. Produire un **rapport de vérification** automatisé intégrable en CI

---

## Spécifications fonctionnelles

### Invariants de sécurité à prouver

```
1. ∀ état s : pression > SEUIL_CRITIQUE → valve = FERMEE dans les 50 ms
2. ∀ t : si capteur_A échoue ∧ capteur_B valide → alerte + mode dégradé
3. ∀ calcul : pas d'overflow dans la conversion ADC → pression_bar
4. L'état FAIL_SAFE est irréversible sans reset matériel explicite
5. Le watchdog est toujours rafraîchi si et seulement si l'état = NOMINAL
```

### Machine à états safety-critical

```rust
#[derive(Clone, Copy, PartialEq, Eq)]
pub enum SafetyState {
    Init,
    Nominal,
    Warning,        // pression > seuil_warning
    Critical,       // pression > seuil_critique → valve fermée
    SensorFault,    // divergence capteurs > seuil_divergence
    FailSafe,       // état terminal irréversible
}

// Transition : Result<SafetyState, TransitionError> — jamais de transition silencieuse
pub fn transition(
    current: SafetyState,
    event: SafetyEvent,
    ctx: &SafetyContext,
) -> Result<SafetyState, TransitionError>;
```

### Preuves Kani

```rust
// Exemple de harness Kani
#[cfg(kani)]
mod proofs {
    use super::*;

    #[kani::proof]
    fn prove_no_overflow_adc_to_pressure() {
        let raw: u16 = kani::any();
        // Prouver que la conversion ne déborde jamais sur u32
        let pressure_mbar = adc_to_pressure_mbar(raw);
        kani::assert(pressure_mbar <= MAX_PRESSURE_MBAR, "overflow impossible");
    }

    #[kani::proof]
    fn prove_fail_safe_is_terminal() {
        let state = SafetyState::FailSafe;
        let event: SafetyEvent = kani::any();
        let ctx: SafetyContext = kani::any();
        // Prouver que FailSafe → FailSafe toujours
        let result = transition(state, event, &ctx);
        kani::assert(result == Ok(SafetyState::FailSafe) || result.is_err(),
                     "FailSafe must be terminal");
    }

    #[kani::proof]
    fn prove_critical_pressure_closes_valve() {
        let pressure: u32 = kani::any_where(|p| *p > SEUIL_CRITIQUE_MBAR);
        let state = evaluate_pressure(pressure);
        kani::assert(state == SafetyState::Critical, "critical pressure detected");
    }
}
```

### Dual-Channel Voteur 2oo2

```rust
pub struct PressureVoter {
    channel_a: PressureSensor,
    channel_b: PressureSensor,
    divergence_threshold_mbar: u32,
}

impl PressureVoter {
    // Retourne la pression validée ou un code de faute
    pub fn vote(&self) -> Result<u32, VoterFault>;
}

pub enum VoterFault {
    SensorAFailed,
    SensorBFailed,
    Divergence { delta_mbar: u32 },
    BothFailed,
}
```

---

## Livrables attendus

- [ ] `safety_state.rs` : machine à états avec toutes les transitions documentées
- [ ] `pressure.rs` : conversion ADC → pression avec bounds prouvés
- [ ] `voter.rs` : logique 2oo2 avec tous les cas de faute
- [ ] `proofs/` : harnesses Kani couvrant les 5 invariants de sécurité
- [ ] `watchdog.rs` : IWDG conditionnel à l'état NOMINAL uniquement
- [ ] CI : `cargo kani` dans GitHub Actions avec rapport de couverture
- [ ] `SAFETY_REPORT.md` : document listant les propriétés prouvées et leur portée
- [ ] Tests de mutation (optionnel : `cargo-mutants`) pour valider les assertions

---

## Critères de qualité

- `cargo kani` : tous les harnesses prouvés (VERIFICATION SUCCESSFUL)
- `cargo miri test` : zéro undefined behavior détecté
- `cargo clippy -- -D warnings` : zéro warning
- Zéro `unwrap()`, `expect()`, `panic!` dans le code de production
- Chaque `unsafe` justifié avec une preuve d'invariant en commentaire
- `SAFETY_REPORT.md` rédigé comme un document d'analyse IEC/ISO (préconditions, postconditions, propriétés)

---

## Ressources

- Kani model checker : https://model-checking.github.io/kani/
- MISRA Rust (draft) : https://misra.org.uk/misra-rust/
- Ferrocéne (Rust certifié ISO 26262) : https://ferrous-systems.com/ferrocene/
- Rustbelt : preuves formelles du système de types Rust
- `cargo-mutants` : https://mutants.rs/

---

## Note sur la pertinence industrielle

Les secteurs qui **exigent** ce niveau de rigueur en 2026 :
- **Automobile** : ISO 26262 ASIL-B/D (Ferrocène certifié)
- **Médical** : IEC 62304 Class B/C (FDA cleared)
- **Aéronautique** : DO-178C DAL B (travaux ANSSI + FAA)
- **Nucléaire** : IEC 61513

Maîtriser Kani + Rust safety-critical te positionne sur un marché avec très peu de profils disponibles.
