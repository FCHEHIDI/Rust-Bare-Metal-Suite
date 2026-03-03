# Projet 06 — HAL générique multi-cible (crate publiable sur crates.io)

## Contexte

Tu développes une crate HAL (Hardware Abstraction Layer) Rust générique, compatible avec plusieurs microcontrôleurs,
et conforme aux traits `embedded-hal 1.0`.  
L'objectif est de créer une bibliothèque **publiable**, documentée, testée, utilisable par d'autres développeurs Rust embarqué.
Ce type de contribution open source est extrêmement valorisé dans la communauté et par les recruteurs.

**Cibles matérielles** :
- STM32F411 (`thumbv7em-none-eabihf`)
- RP2040 (`thumbv6m-none-eabi`)
- nRF52840 (`thumbv7em-none-eabihf`)

**Crates de référence** : `embedded-hal 1.0`, `embedded-hal-async`  
**Environnement** : `#![no_std]` pour la crate principale

---

## Objectifs du projet

1. Définir une **API abstraite unifiée** pour GPIO, I2C, SPI, UART, ADC, PWM
2. Implémenter les **backends concrets** pour chaque cible via les PAC respectifs
3. Écrire une **crate d'exemple** multi-cible : même code applicatif tourne sur les 3 MCU
4. Publier sur **crates.io** avec documentation `rustdoc` complète
5. Mettre en place une **CI GitHub Actions** : build croisé pour les 3 cibles
6. Écrire des **tests d'intégration** via `embedded-hal-mock`

---

## Spécifications techniques

### Structure de la crate workspace

```
hal-multiboard/
├── Cargo.toml              (workspace)
├── hal-core/               ← traits + types communs (no_std)
│   ├── src/lib.rs
│   ├── src/gpio.rs
│   ├── src/i2c.rs
│   ├── src/spi.rs
│   └── src/adc.rs
├── hal-stm32f4/            ← backend STM32F411
│   └── src/lib.rs
├── hal-rp2040/             ← backend RP2040
│   └── src/lib.rs
├── hal-nrf52/              ← backend nRF52840
│   └── src/lib.rs
├── examples/
│   ├── bme280-sensor/      ← même code, 3 targets
│   └── blinky/
└── .github/workflows/ci.yml
```

### Traits à implémenter (conformes embedded-hal 1.0)

```rust
// Dans hal-core
pub trait DigitalOutput {
    type Error;
    fn set_high(&mut self) -> Result<(), Self::Error>;
    fn set_low(&mut self) -> Result<(), Self::Error>;
    fn toggle(&mut self) -> Result<(), Self::Error>;
}

pub trait I2cMaster {
    type Error;
    fn write(&mut self, addr: u8, bytes: &[u8]) -> Result<(), Self::Error>;
    fn read(&mut self, addr: u8, buf: &mut [u8]) -> Result<(), Self::Error>;
    fn write_read(&mut self, addr: u8, wr: &[u8], rd: &mut [u8]) -> Result<(), Self::Error>;
}

pub trait AdcChannel {
    type Error;
    fn read_raw(&mut self) -> Result<u16, Self::Error>;
    fn read_voltage_mv(&mut self, vref_mv: u16) -> Result<u16, Self::Error>;
}
```

### CI GitHub Actions

```yaml
# .github/workflows/ci.yml
strategy:
  matrix:
    target:
      - thumbv7em-none-eabihf   # STM32F4 + nRF52
      - thumbv6m-none-eabi      # RP2040
jobs:
  build:
    steps:
      - uses: actions/checkout@v4
      - run: rustup target add ${{ matrix.target }}
      - run: cargo build --target ${{ matrix.target }} --release
      - run: cargo clippy --target ${{ matrix.target }} -- -D warnings
      - run: cargo test --lib  # tests host-side avec mocks
```

---

## Livrables attendus

- [ ] `hal-core` : traits complets pour GPIO, I2C, SPI, UART, ADC, PWM
- [ ] `hal-stm32f4` : implémentation concrète fonctionnelle
- [ ] `hal-rp2040` : implémentation concrète fonctionnelle
- [ ] Exemple `bme280-sensor` compilant sur les 2 cibles avec le même `main.rs`
- [ ] CI GitHub Actions verte sur les 3 targets
- [ ] Documentation `rustdoc` avec exemples dans chaque trait (`/// # Examples`)
- [ ] `CHANGELOG.md` + `Cargo.toml` avec métadonnées crates.io complètes
- [ ] `README.md` avec badge CI, badge crates.io, exemple d'utilisation

---

## Critères de qualité

- `cargo doc --no-deps` : zéro warning de documentation
- Tous les types publics documentés avec au moins une ligne
- `cargo publish --dry-run` réussi pour `hal-core`
- Semantic versioning respecté dès la v0.1.0
- Pas de dépendances inutiles (vérifier avec `cargo-deny`)

---

## Ressources

- embedded-hal 1.0 migration guide : https://github.com/rust-embedded/embedded-hal/blob/master/docs/migrating-from-0.2-to-1.0.md
- embedded-hal-mock pour les tests : https://docs.rs/embedded-hal-mock
- Guide publication crates.io : https://doc.rust-lang.org/cargo/reference/publishing.html
