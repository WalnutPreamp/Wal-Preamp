# Measurements of the breadboard build

Five charts from the two-breadboard build in `breadboard/`, measured on 1 and 4 December 2026 and set against the figures calculated from the traced schematic.

## What was measured

A copy of the preamp built on breadboards from the traced schematic, with new-old-stock TAB1043s. Fixed resistors and wire links stand in for the pots and switches. There is no pickup and no output transformer, so the charts show the electronics only.

This is not the original preamp. The measurements check the calculations and show that the traced circuit works as a design. They do not confirm the trace itself: only a sweep of the original can do that, and it has not been done.

## How

- QuantAsylum QA402 audio analyser, swept sine at −20 dBV (100 mV) into one string input.
- DC conditions with a meter.
- Bridge channel on 1 December, neck channel on 4 December 2026.

## Reading the charts

- **Lines** are calculated: the full traced filter network on each board, solved at each frequency, including the coupling and feedback parts and the load of the blend network.
- **Dots** are measured on the breadboard.
- In the three filter charts, 0 dB is the level going into the filter, so the gain of the input stage is taken out. The other two charts run from the string input to the output.
- **The bridge curves include two corrections fitted to the bridge measurements:** an op-amp bandwidth of 0.48 MHz, and the 10n input coupling capacitor taken as 5.8n. The agreement shown for the bridge is therefore partly by construction. The neck curves use the traced values unchanged.

## The charts

| File | What it shows |
|---|---|
| `bridge filter sweep, measured vs calculated - 1 Dec 2026` | Bridge filter with the knob pushed in, at three settings. The corner moves from about 2.9 kHz (brightest) to 235 Hz (darkest), as calculated |
| `neck filter sweep, measured vs calculated - 4 Dec 2026` | Neck filter with the knob pushed in, at its brightest and middle settings. Both follow the calculation. The darker settings were not measured |
| `filter knob pulled vs pushed, both filters measured - 5 Dec 2026` | Pulling the filter knob adds a resonant peak: +14.2 dB measured on the bridge at its middle setting (+13.5 dB calculated) and +13.4 dB on the neck at its brightest (+13.8 dB calculated) |
| `neck channel to output, attack on and off, measured vs calculated - 4 Dec 2026` | String input to output with pick attack off and on, neck filter at its brightest. Pick attack brings back the treble above about 5 kHz and leaves a dip near 3.8 kHz, where the main and attack signals cancel: −14.7 dB measured, −15.6 dB calculated, about 9 dB below the passband |
| `bridge channel response, input to output, annotated - 1 Dec 2026` | The analyser's own plot of the bridge channel from string input to output, filter at its brightest, with notes on each feature |

## Results in brief

| Quantity | Calculated from the trace | Measured on the breadboard |
|---|---|---|
| Bridge filter corner, brightest to darkest | about 2.8 kHz to 235 Hz | 2.9 kHz to 235 Hz |
| Peak with the filter knob pulled | about +14 dB | +14.2 dB (bridge, middle), +13.4 dB (neck, brightest) |
| Neck low-end lift | +2.6 dB at 25 Hz | about +2.5 dB at 24 Hz |
| Bridge low-end lift | +5.9 dB at 35 Hz | about +4 dB at 35 Hz |
| Loss in the blend network, blend fully one way | about 18 dB | 18.0 dB on each channel |
| Output stage treble roll-off, gain trimmer at about 250k | 2.9 kHz | about 3 kHz (trimmer at 246k) |
| Supply current, whole preamp | not calculated | 1.26 mA |

## Limits

- The bridge low-end lift is the one figure that differs from its calculation. The likeliest cause is one capacitor, which is still to be checked.
- Above about 5 kHz the measured response falls faster than the calculation.
- The breadboard ran with the output gain trimmer at 246k. The original's is set to full gain, where the output stage is calculated to be about 6 dB louder and to roll off from about 1.45 kHz. That has not been measured.
- One breadboard build was measured. Nothing here says how much one preamp differs from another.
