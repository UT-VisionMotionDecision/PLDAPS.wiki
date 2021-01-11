## What are they?

Beyond traditional/simple TTL sync pulses for timing synchronization between various machines (stimulus, ephys, ...), event syncs in PLDAPS are sent as strobed 'digital words' to signal the timing/occurrence of distinct events during the experiment.

Strobed word values can range from 0 to _approximately_ 2^15.

- Upper limit is "approximate" because certain hardware setups of Plexon Omniplex system will shave off the upper bit of the expected 16-bit digital word range.

## How are they used?

- datapixx DIO

`pds.datapixx.strobe` [classic/direct]

- sends strobe value immediately
- where possible, use of `strobeQueue` is recommend over this direct method

`pds.datapixx.strobeQueue` [modern/scheduled]

- schedule strobe values by adding them to the queue as:  `p.trial.datapixx.strobeQ(end+1) = yourValue`
- `pldapsDefaultTrial.m`>>`frameDrawingFinished`:  just before the next stimulus frame is 'flipped', PLDAPS will send all queued strobe values with minimal inter-strobe latency (1e-7 sec, circa 2020) between each strobe so that events can be safely discriminated downstream.
  - _Note: queue timing interval is based on specs of Plexon Omniplex (see Omniplex-User-Guide.pdf, sec9.1 p252).
  - the minimal inter-strobe interval may be different for other/older systems; _**always** be sure to confirm your own system settings & validity prior to firing off a boatload of experiments._

### Special values/ranges

**> 2^14** PLDAPS unique trial numbers
- 'Unique trial numbers' are sent with a base value of 2^14 added to them for easy identification & to prevent intermingling with other event signals
- by default, all event values >2^14 are trimmed during syncing with `syncPlexon2PDS.m`

**> 1000** condMatrix condition indices
- The condition index [`condIndex`] of each stimulus presented by a condMatrix 'matrixModule' is sent with a base value of `p.condMatrix.baseIndex` (def= 1,000)

- `pmBase.m`>>`checkState`:  condMatrix condition syncs aren't sent until matrixModule stimulus OFFSET!
  - This is by design (...for better or worse) because that way _**only completed presentations produce a sync**_.
  - However, this means response windows computed from these events must be defined _relative to the OFFSET TIMESTAMP_.

**0 - 1,000** direct event syncs
- Some standard PLDAPS trial event syncs are sent directly during `pldapsDefaultTrial.m`
- These are established during `pldapsDefaultTrial`>>`experimentPostOpenScreen` when `defaultBitNames(p)` is called
  - The values that this creates in `p.trial.events` are relative _**legacy usage**_ from days before strobed word values (when direct 'bit flips' were used as syncs), and are probably due to be updated/pruned  --TBC, Jan 2021

