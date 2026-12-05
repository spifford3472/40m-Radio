# 40 m LSB transceiver build order

This is the approved build and test sequence for the first 40 m LSB transceiver. The numbered list follows the functional block diagram in Geoff's master notebook. The receive stages start at the speaker end so each new stage has a working stage to feed.

| # | Module | Purpose |
|---:|---|---|
| 1 | DC power distribution | Take power from the existing 13.8 V supply, protect against reversed polarity, and provide a steady feed for the oscillators and a dedicated feed for the power amplifier. |
| 2 | Receive audio amplifier | Drive the speaker and provide the AF gain control. Test it with an audio signal first. |
| 3 | Analog VFO and buffer | Generate the variable frequency set by the tuning dial and feed the receive and transmit mixers. The buffer isolates the oscillator from the circuits it drives. |
| 4 | BFO / carrier oscillator | Provide the fixed frequency reference the receiver uses to recover voice and the transmitter uses to generate sidebands. |
| 5 | Receive product detector | Combine the incoming SSB signal at the intermediate frequency (IF) with the BFO signal to recover voice audio. |
| 6 | SSB IF filter | Set the receiver's voice bandwidth and select one sideband when generating the transmit signal. |
| 7 | Receive IF amplifier | Boost the weak IF signal before it reaches the product detector. |
| 8 | Receive mixer | Use the VFO signal to move the selected 40 m station to the fixed IF. |
| 9 | Receive RF input stage | Filter incoming signals for 40 m before they reach the mixer and provide a place for the RF gain control. |
| 10 | Microphone amplifier | Bring voice audio up to the level the balanced modulator needs and provide the mic gain control. |
| 11 | Transmit balanced modulator | Combine mic audio with the carrier oscillator to generate two sidebands with the carrier suppressed. Feed the result to the SSB IF filter. |
| 12 | Transmit mixer and 40 m band-pass filter | Move the filtered IF signal to the dialed frequency and select the wanted 40 m mixer output. |
| 13 | RF driver and power amplifier | Raise the transmit signal to the 20 W PEP target while preserving the voice waveform. |
| 14 | Transmit output low-pass filter | Reduce harmonics from the power amplifier before the signal reaches the antenna port. |
| 15 | PTT and transmit/receive switching | Route the shared antenna connection between RX and TX, mute the receiver during transmit, and enable the transmitter in the right sequence. |

## Bench checkpoints

- **After #9.** Listen with the complete receiver.
- **At #12.** Verify the low-level transmit signal is 40 m LSB before connecting the power amplifier.
- **After #15.** Test the complete radio into a dummy load before an on-air check.

## Open design decisions

- Choose the IF frequency, filter passband, and mixer frequency plan together before fixing the oscillator frequencies in #3 and #4.
- Decide whether #6 uses one physical IF filter switched between receive and transmit or a separate filter for each path.
- The optional ESP32 frequency display can be added after the core radio works.
