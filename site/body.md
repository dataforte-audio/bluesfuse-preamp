The BB Preamp is a Tube Screamer derivative with a two-band tone control
and far more gain on tap than the pedal it descends from. BluesFuse models it
from Aion FX's 2021 trace, which covers five variants rather than one: the
original BB 1.5, the Andy Timmons BB-AT, the Custom Shop's switchable-comp and
restored-MID versions, and the Bass BB.

MODEL selects the variant, and COMP selects the clipping arrangement where the
traced pedal had a switch. The audio path is not a filter-chain approximation:
the input stage, the clipper (solved per sample with Newton iterations), the
tone stack and the volume stage are the traced topologies, with the 4558's
±3.6 V rails acting as a smooth limiter.

## Deviations

IC1B uses a finite gain-bandwidth op-amp: the Bass BB's C7 positive-feedback
path is unstable with an ideal one, and MID is disabled in the Bass model for
the same reason — as it is in hardware. The README lists every estimate.
