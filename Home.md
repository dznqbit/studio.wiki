## Synthesizers
#### CZ-1
- [Receive sysex](#receive-sysex-cz-1)

#### DX7
- [Write Current Patch](#write-current-patch-dx-7)
- [Receive sysex](#receive-sysex-dx-7)

#### Kiwi 106
- Write patches via sysex

#### Wavestation
- Write patches via sysex

## CZ-1
### Receive sysex (CZ-1)
#### Enable sysex messages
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

1. **Bulk Export**: this is a package of up to 64 patches, written immediately, overwriting whatever patches previously existed.
1. **Patch Preview**: this is a single-patch preview mode that writes to some limbo. You can preview the patch in this limbo, and if you like it you may save it (eg `WRITE` > `A1`).

## DX7
### Write Current Patch (DX-7)
1. Choose target bank.
1. Hold the `STORE` button. 
1. Select target patch, using the `1-32` button if necessary.
1. Tap `YES`.

### Receive sysex (DX-7)
#### Disable memory protect
Tap `EDIT` > `14`, select `INT` and tap `-1/OFF`

#### Receive MIDI Dump
1. Select Grey Matter bank for overwriting.
2. Play sysex file.

## Routing and Configuration
#### SP1200
- can receive song position information
- cannot receive pattern change info
- cannot do multi-pitch via MIDI :(
