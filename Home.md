## Routing and Configuration
#### SP1200
- can receive song position information
- cannot receive pattern change info
- cannot do multi-pitch via MIDI :(

## Synthesizers
#### CZ-1
- Write patches via sysex

#### DX7
- Write patches via sysex

#### Kiwi 106
- Write patches via sysex

#### Wavestation
- Write patches via sysex

## CZ-1
### Receive patches via sysex
#### Configure the CZ-1 to receive sysex messages
Per [This article](https://www.kasploosh.com/cz/13549-how_to_transfer_sysex/midiox-cz1-send/):
1. Tap `MIDI` > `Down` to navigate to the sysex screen.
1. Your screen should read 
  ```
  SYSTEM EXCLUSIVE
  TONE DATA=DIS
  ```
3. Tap `▲` to enable sysex receive.
4. Screen should read
  ```
  SYSTEM EXCLUSIVE
  TONE DATA=ENA
  ```
#### Select Normal Mode
The `Operational Memory` mode will prevent sysex messages from being received.

1. Tap `Normal` to exit Operational Memory, if it's enabled.

#### Sysex Modes
The CZ-1 can receive two different styles of sysex data.

1. **Bulk Export**: this is a package of 64 patches, written immediately, overwriting whatever patches previously existed.
1. **Patch Preview**: this is a single-patch preview mode that writes to some limbo. You can preview the patch in this limbo, and if you like it you may save it (eg `WRITE` > `A1`).