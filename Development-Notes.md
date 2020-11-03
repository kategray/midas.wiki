## Development Notes
All information on this page was either a result of original development, or gathered from publicly available information.  It's entirely possible that the information on this page is wrong, possibly in subtle, bug-causing ways.

I am not under NDA to NXP, please do not provide me any information covered under NDA between you and them.

### Card information

The midas applet is designed to run on a NXP J2A040, with the ATR "[3BFD1300008131FE4500125553554D49444153000000F6](https://smartcard-atr.apdu.fr/parse?ATR=3BFD1300008131FE4500125553554D49444153000000F6)".

### Security Domain

The issuer security domain on the card has an AID of `A000000003000000`.

### Memory Map

Readable memory seems to begin at address "C0 00 F0".

### Card Diversification Keys

Each card has a 10 byte card diversification key.  We use it to derive keys.  The default key appears to be created from the CPLC data, and can be read using the INITIALIZE UPDATE command.

The default construction for this card appears to be from the Key Diversification Data example.  The format is:
[Last bytes of Security Domain AID, 2 Bytes]  [IC Fabrication Date, 2 Bytes] [IC Serial Number, 4 Bytes] [Batch Identifier, 2 Bytes]

The Key Diversification Data is stored at address 0xC00100, and can be read with the command `C0 B0 03 E7 0A`.  

It can be written with the following command:

`C0 D6 03 E7 0A [XX XX XX XX XX XX XX XX XX XX]`

This command should be after unlocking the card with the transport key, and before locking the card at the end of the pre-personalization stage with `01 00 00 00`.  It will return "90 00" if it succeeds.

You can test this by running globalplatform with the -d, -v, and -i flags, and looking for the "50" command.  An example of when the diversification key was set to "00 01 02 03 04 05 06 07 08 09".

```shell
[TRACE] GPSession - Generated host challenge: 20640C402A119E46
A>> T=1 (4+0008) 80[50]0000 08 20640C402A119E46 00
A<< (0028+2) (78ms) [00010203040506070809]FF020002598DD3961BFDA9603175391D9ACF 9000
[DEBUG] GPSession - Host challenge: 20640C402A119E46
[DEBUG] GPSession - Card challenge: 0002598DD3961BFD
```


### CPLC DATA

The CPLC data contains a lot of information about the card, including the IC fabricator, Operating System ID and Release Level, and Personalizer.

On MIDAS cards, this information is replaced with depersonalized data.  The data is 42 bytes long, stored at C000F8. It can be read with `C0 B0 00 F8 2A`.  

CPLC data can be set to depersonalized values that won't cause errors in GlobalPlatform Pro with the command in the initialization script below.  The resulting data looks like this:

```shell
CPLC: ICFabricator=FFFF
      ICType=FFFF
      OperatingSystemID=FFFF
      OperatingSystemReleaseDate=0365 (2010-12-30)
      OperatingSystemReleaseLevel=FFFF
      ICFabricationDate=0365 (2010-12-30)
      ICSerialNumber=FFFFFFFF
      ICBatchIdentifier=FFFF
      ICModuleFabricator=FFFF
      ICModulePackagingDate=0365 (2010-12-30)
      ICCManufacturer=FFFF
      ICEmbeddingDate=0365 (2010-12-30)
      ICPrePersonalizer=FFFF
      ICPrePersonalizationEquipmentDate=0365 (2010-12-30)
      ICPrePersonalizationEquipmentID=FFFFFFFF
      ICPersonalizer=FFFF
      ICPersonalizationDate=0365 (2010-12-30)
      ICPersonalizationEquipmentID=FFFFFFFF
```

### Issuer Identification Number (IIN)
The IIN is one of the tools available to uniquely recognize a card.  This will generally begin with the tag 42, and the length.  For example,
for a IIN of "MIDAS", the data could be encoded as `42 05 4d 49 44 41 53`.

We can write the IIN with the Put Data command sent to the GlobalPlatform applet:
`80 DA 00 42 07 42 05 4d 49 44 41 53`.

### Initialization Script
This is a basic initialization script, adapted from sources found online.
```
; Enter Pre-Personalization Mode.  This is the default transport key 
for the cards found on AliExpress and eBay.  Yours may differ.
00 A4 04 00 10 C238E449F725B1510EAA699550CABA16 [90 00]

; Reset card to default values
00 F0 00 00 [90 00]

; Set the warm historical byte length and bytes
C0 D6 01 59 01 [0D] [90 00]
C0 D6 01 5A 0D [00 12 55 53 55 4D 49 44 41 53 00 00 00] [90 00]

; Set the warm protocol (T=1)
C0 D6 01 47 01 [0F] [90 00]

; Set the cold historical byte length and bytes
C0 D6 01 36 01 [0D] [90 00]
C0 D6 01 37 0D [00 12 55 53 55 4D 49 44 41 53 00 00 00] [90 00]

; Set the cold protocol (T=1)
C0 D6 01 24 01 [0F] [90 00]

; Obliterate the CPLC data
C0 D6 00 F8 2A [FFFFFFFFFFFF0365FFFF0365FFFFFFFFFFFFFFFF0365FFFF0365FFFF0365FFFFFFFFFFFF0365FFFFFFFF] [90 00]

; Set the secure channel keys
C0 D6 03 05 10 404142434445464748494A4B4C4D4E4F [90 00]
C0 D6 03 21 10 404142434445464748494A4B4C4D4E4F [90 00]
C0 D6 03 3D 10 404142434445464748494A4B4C4D4E4F [90 00]

; Set the diversification key
C0 D6 03 E7 0A [XX XX XX XX XX XX XX XX XX XX] [90 00]

; End pre-personalization
; 00 10 00 00 [90 00]

; Lock the card, permanently disabling access to pre-personalization
; 00 00 00 00 [90 00]
```