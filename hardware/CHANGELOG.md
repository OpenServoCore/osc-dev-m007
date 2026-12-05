# OSC Dev M007 - Changelog

Hardware revisions of the OSC Dev M007 (`osc-dev-m007`) board, newest first.

## Rev A

**Status:** Built and working. A Rev. A board was built. It powers up, and its motor drive and current sensing work. It has no OpenServoCore firmware. The board is meant for future BLDC work. The other figures in the README and under `docs/` are design targets. The current sensing uses the internal amplifier of the chip. This is an older design, and it is not optimized.

Rev. A is the first revision. It has a CH32M007E8U7 with six MOSFETs (three complementary pairs) on a 50 x 50 mm, 6-layer board. The layout is for bench work, with screw terminals for the motor and every signal on a labelled connector or test point. The board silk reads `OSC Dev M007 Rev. A`.
