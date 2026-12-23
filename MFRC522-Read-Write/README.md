# MFRC522 RFID Read/Write Examples

Two Arduino examples for reading and writing personal data stored on MIFARE-compatible RFID cards using an MFRC522 reader.

## Sketches

- `rfid_write_personal_data/` — writes the example personal-data structure to a card.
- `rfid_read_personal_data/` — reads data written by the companion sketch.

These examples are preserved from the supplied archive and include their original wiring comments and attribution.

## Hardware and dependency

- Arduino-compatible board
- MFRC522 RFID reader
- MIFARE-compatible card or tag
- `MFRC522` library (commonly installed as the MFRC522 library by Miguel Balboa)
- `SPI` library from the Arduino core

## Use

Upload the write sketch first and use a test card. Then upload the read sketch to inspect the stored data. Follow the wiring table in the source comments for your exact board; SPI pins differ between Arduino models.

## Security note

These are demonstration examples, not secure credential storage. Do not use the default/example keys or this sample data layout for access control or payment systems.
