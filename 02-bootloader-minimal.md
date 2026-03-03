# Projet 02 — Bootloader minimal bare-metal Rust

## Contexte

Tu développes un bootloader minimal pour un microcontrôleur STM32F411.  
Le bootloader réside en flash basse (secteur 0), vérifie une image applicative stockée en flash haute,
puis transfère l'exécution à l'application après validation.  
Ce projet est fondamental dans l'industrie embarquée : OTA, mises à jour sécurisées, production de firmware.

**Cible matérielle** : STM32F411 (Nucleo-F411RE) — ARM Cortex-M4  
**Toolchain** : `thumbv7em-none-eabihf`  
**Environnement** : `#![no_std]` `#![no_main]`

---

## Objectifs du projet

1. Implémenter le **stage 0** : initialisation minimale (stack pointer, remapping vecteurs)
2. Implémenter la **vérification d'intégrité** de l'image applicative (CRC32 ou SHA-256 tronqué)
3. Implémenter le **chargement de l'application** : manipulation du vecteur VTOR, saut propre
4. Implémenter un **mode recovery** : si l'image est invalide, rester en attente UART (XMODEM simplifié)
5. Implémenter la **programmation flash** depuis UART : recevoir une image et l'écrire en flash haute
6. Écrire une **application de test** minimaliste (blink LED) déployable via le bootloader

---

## Spécifications techniques

### Layout mémoire (memory.x)

```
MEMORY
{
    /* Bootloader : secteurs 0-1 (32 Ko) */
    FLASH_BL  : ORIGIN = 0x08000000, LENGTH = 32K
    /* Application : secteurs 2-7 (480 Ko) */
    FLASH_APP : ORIGIN = 0x08008000, LENGTH = 480K
    /* RAM partagée */
    RAM       : ORIGIN = 0x20000000, LENGTH = 128K
}
```

### Séquence de boot

```
Reset → init_stack() → init_clock() → check_image() → [valid] → jump_to_app()
                                                      → [invalide] → recovery_mode()
```

### Structure de l'en-tête d'image applicative

```rust
#[repr(C)]
pub struct AppHeader {
    pub magic: u32,         // 0xDEADBEEF
    pub version: u32,       // semver encodé
    pub size: u32,          // taille image en octets
    pub crc32: u32,         // CRC32 de l'image (hors header)
    pub entry_point: u32,   // adresse du vecteur Reset_Handler
}
```

### Jump to application

```rust
unsafe fn jump_to_app(app_base: u32) {
    // 1. Repointer VTOR
    // 2. Lire le stack pointer initial
    // 3. Lire l'adresse du Reset_Handler
    // 4. Configurer MSP
    // 5. Brancher
}
```

---

## Livrables attendus

- [ ] `bootloader/` : crate no_std complète avec `memory.x` propre
- [ ] `app-test/` : application blink déployable via le bootloader
- [ ] `check_image()` : vérification CRC32 fonctionnelle
- [ ] `jump_to_app()` : saut sécurisé avec VTOR repositionné
- [ ] `recovery_mode()` : réception UART basique d'une image binaire
- [ ] `flash_write()` : écriture en flash avec effacement de secteur préalable
- [ ] Script Python `flash_tool.py` pour envoyer une image depuis le PC
- [ ] Documentation ASCII du layout mémoire et du flux de boot

---

## Critères de qualité

- Aucun `unwrap()`, toutes les erreurs de flash et UART gérées
- `unsafe` limité et documenté (uniquement pour le jump et l'accès aux registres)
- Taille du bootloader < 32 Ko (vérifiable via `cargo size`)
- Reproductible : build déterministe (pas de timestamps dans le binaire)
- Testé avec une image corrompue (CRC invalide) → doit rester en recovery

---

## Points d'attention Rust spécifiques

- Désactiver le LTO ou le configurer correctement pour éviter que le compilateur optimise le jump
- `core::arch::asm!` pour la manipulation du stack pointer
- Section `.bootloader_header` placée à une adresse fixe via linker script
- `#[link_section = ".app_header"]` pour l'en-tête de l'application
