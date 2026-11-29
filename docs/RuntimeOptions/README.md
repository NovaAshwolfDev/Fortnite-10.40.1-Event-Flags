# Runtime Options.

### NightNight
NightNight is the actual event itself, not limited to just the lobby but also in-game itself.
- `bShouldAllowNightNightMode`: Whether NightNight mode is enabled or not.
- `bForceEverybodyToGoNightNight`: Toggles whether NightNight is forced or uses the documented event flag.
### RockyRidge:
RockyRidge is the fake lobby seen when all the event flags for NightNight (Including `survey_br_nick_001`, `kevin_says_hello` and `EventFlag.LobbySeason10_1`) are enabled.
- `RockyRidgePath`: The path to the Frontend Scene for RockyRidge. (Defaults to `/Game/UI/Foundation/RockyRidge/FrontEnd_RockyRidge.FrontEnd_RockyRidge_C`)
- `RockyRidgeMode`: The mode RockyRidge is in. (Defaults to 2)
- `RockyRidgeFlags`: The flags used by RockyRidge. (Default is unknown at this time but could just be `NightNightFrontend` ?)
