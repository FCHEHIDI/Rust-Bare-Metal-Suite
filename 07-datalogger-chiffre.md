# Projet 07 — Datalogger temps réel avec chiffrement AES embarqué

## Contexte

Tu développes un **datalogger industriel** sur microcontrôleur STM32F411 :
acquisition de capteurs à haute fréquence, stockage chiffré sur flash SPI externe (W25Q64),
et export via USB Mass Storage Class (MSC) — le MCU apparaît comme une clé USB.  
Ce projet couvre IoT industriel, objets connectés sécurisés, boîtes noires embarquées.

**Cible matérielle** : STM32F411 — ADC, SPI (W25Q64 NOR Flash 8 Mo), USB FS  
**Environnement** : `#![no_std]` `#![no_main]`  
**Chiffrement** : AES-128-CBC (implémentation soft ou via crypto accelerator STM32)

---

## Objectifs du projet

1. Implémenter l'**acquisition ADC** en DMA : 4 canaux, 1 kHz, buffer double (ping-pong)
2. Implémenter le **driver W25Q64** : lecture, écriture page (256B), effacement secteur (4 Ko)
3. Implémenter **AES-128-CBC** en no_std (crate `aes` + `cbc` ou implémentation manuelle)
4. Implémenter un **système de fichiers minimal** : index de sessions, allocation séquentielle
5. Implémenter le **USB MSC** : exporter la flash comme périphérique de stockage de masse
6. Implémenter un **watchdog** matériel et une LED de statut

---

## Spécifications techniques

### Pipeline d'acquisition

```
ADC DMA (ping-pong) → Ringbuffer → [Encrypt AES-CBC] → W25Q64 Flash
                                                              ↕
                                                       USB MSC ← PC
```

### Format de fichier sur flash

```
SESSION_HEADER (64 octets, chiffrée) :
  magic:       [u8; 4]   = b"DLOG"
  session_id:  u32
  start_ts:    u64       // timestamp ms
  sample_rate: u16       // Hz
  channel_cnt: u8
  iv:          [u8; 16]  // IV AES pour cette session

DATA_BLOCK (256 octets, chiffré AES-128-CBC) :
  samples:     [u16; 124] // 4 canaux × 31 échantillons
  padding:     [u8; 8]
```

### Interface W25Q64

```rust
pub struct W25q64<SPI> {
    spi: SPI,
    cs: OutputPin,
}

impl<SPI: SpiMaster> W25q64<SPI> {
    pub fn read(&mut self, addr: u32, buf: &mut [u8]) -> Result<(), FlashError>;
    pub fn write_page(&mut self, addr: u32, data: &[u8; 256]) -> Result<(), FlashError>;
    pub fn erase_sector(&mut self, addr: u32) -> Result<(), FlashError>;
    pub fn wait_ready(&mut self) -> Result<(), FlashError>;
    pub fn read_jedec_id(&mut self) -> Result<u32, FlashError>;
}
```

### Chiffrement AES

```rust
use aes::{Aes128, cipher::{BlockEncryptMut, KeyIvInit}};
use cbc::Encryptor;

type Aes128CbcEnc = Encryptor<Aes128>;

pub fn encrypt_block(key: &[u8; 16], iv: &[u8; 16], plaintext: &mut [u8; 256]) {
    // Chiffrement in-place, padding PKCS7 si nécessaire
}
```

### USB MSC

- Utiliser `usbd-mass-storage` ou implémenter SCSI minimal (READ_CAPACITY, READ10, WRITE10)
- La flash W25Q64 est exposée comme un disque de 8 Mo avec secteurs de 512 octets
- FAT32 optionnel (lecture depuis le PC sans driver)

---

## Livrables attendus

- [ ] `adc_dma.rs` : acquisition DMA ping-pong 4 canaux fonctionnelle
- [ ] `w25q64.rs` : driver flash complet avec tous les opcodes nécessaires
- [ ] `crypto.rs` : chiffrement/déchiffrement AES-128-CBC
- [ ] `logger.rs` : gestionnaire de sessions avec index en flash
- [ ] `usb_msc.rs` : export USB Mass Storage
- [ ] `watchdog.rs` : IWDG matériel avec reset automatique
- [ ] Script Python `decrypt_log.py` : déchiffrement et visualisation des données sur PC
- [ ] Tests : validation round-trip encrypt/decrypt sur vecteurs de test AES connus

---

## Critères de qualité

- Aucune perte d'échantillon à 1 kHz pendant 60 secondes (vérifiable en post-traitement)
- Données correctement déchiffrables par `decrypt_log.py`
- Flash reconnu comme périphérique USB sur Windows et Linux
- AES validé sur les vecteurs de test NIST AES-128-CBC
- Consommation RAM < 32 Ko pour le stack complet (à mesurer via `cargo size`)

---

## Extension optionnelle

- Ajouter **HMAC-SHA256** pour l'authenticité des sessions (intégrité + chiffrement)
- Implémenter **FAT32** pour lecture directe depuis le PC sans outil spécial
- Ajouter une interface **BLE** (nRF52840 comme coprocesseur) pour export sans fil
