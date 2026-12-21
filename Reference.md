# DataCenter Tycoon: Modding Reference

Generated from the game (version 1.0.3) by `Scripts/Modding/make_mod_reference.py`. Everything here is what mods can read and change.
The guide (Guide.md) explains how to use it.

Contents: [Settings](#settings-tweak-target-settingsname) · [Data assets](#data-assets-tweak-target-assetpath) · [Buildables](#buildables) · [Hardware parts](#hardware-parts) · [Supply items](#supply-items) · [Outfits](#outfits) · [Blueprint API](#blueprint-api)

## Settings (tweak target `settings:<Name>`)

Each block is one settings object. A tweak names it without the leading `U`, for example `settings:DCTSupplySettings`, and changes
the fields listed below (`set`, `mul`, `add`, `clamp`). Lists and structs are reached with paths such as `Items[3].Price`
(counted from 1). Values are the defaults of the game.

### DCTAgiSettings

Project AGI and the endless mode (1.0 wave 5, Docs/Impl_1.0/01_Design.md section 7, plan 5.8; Project Settings -> Game -> DCT Project AGI). Every number of UDCTAgiComponent lives here. Wave 6 balance (Docs/Impl_1.0/log_balance.md, sim Scripts/econ/rules_v6.py variant w6, incl. its review fixes): stages 1-3 take ~35-40 min each for an engaged player (careful 35-65), the launch ~10 min; the final...

| Field | Type | Default | What it does |
|---|---|---|---|
| `UnlockLevel` | int | 12 | Company level that opens Project AGI (12 = AGI Lab). Full game only. |
| `DataTokens` | int | 50000000 | Tokens stored (in the storage: capacity and pool) for version 1. Wave 6: 20M -> 50M (sim: the storage build + fill took 15-19 min, now ~36). |
| `RunGeneration` | name | Gen6 | The model generation the run trains (UDCTModelCatalog::Generations id). |
| `RunTokensPerSecond` | float | 30000.000000 | tok/s the run's racks must make (version 1) for the run's clock to count. Wave 6: 20k -> 30k with RunMaxRacks 16 - more than 16 of the fastest racks make (a B300 rack ~0.9k tok/s), so the run needs ~3 mainframes with... |
| `RunSeconds` | float | 1800.000000 | Seconds at that speed (company time). Wave 6: 900 -> 1800 (stage 2 ~36 min with the start; 15 min made it a 24-min stage). |
| `RunAvailability` | float | 0.990000 | Availability the run needs: running rack-seconds / rack-seconds of its racks, measured from its first moment at the target speed (like a cloud contract's SLA). Below it at the end of the run time the run goes on until... |
| `RunTokens` | int | 8000000 | Price of the run in tokens (version 1; paid at the start like every training). Wave 6: 4M -> 8M (twice the run's work). |
| `RunMaxRacks` | int | 16 | Most racks on the run (version 1). Wave 6: 40 -> 16 - with 40 the racks alone made the speed and the mainframe was optional; with 16 the finale needs the L10 / L11 flagship (plan 4.6: "for Titan, Frontier and AGI the... |
| `RunSize` | int | 2 | The run's model settings (UDCTModelCatalog Sizes / DataSets index, Focuses id): what the AGI model it trains is. |
| `RunData` | int | 2 |  |
| `RunFocus` | name | Allround |  |
| `RunAlignment` | float | 1.000000 | 0 = unfiltered, 1 = aligned (FDCTModelResearchSettings::Alignment): the AGI model is trained aligned. |
| `bRushRun` | bool | True | The run starts with Rush (first in the staffing order, takes unpinned racks from other projects; the players can switch it off). |
| `RunRepickSeconds` | float | 60.000000 | Wave 6 review: while Rush is on and the run is below its speed it takes the company's fastest racks again this often (UDCTProjectManagerComponent::PickFastestRacks: by spec tok/s in Projects mode, so mainframes first,... |
| `LoadGraceSeconds` | float | 30.000000 | After a load nothing of the run is measured for this long (generators and racks start up again). |
| `ResearchPoints` | float | 24000.000000 | Research points (the researchers' output per second over time; version 1). Wave 6: 5,000 -> 24,000 (log_balance.md 'Review fixes'): researchers unlock at L5 and speed up trainings, so a player has them long before L12... |
| `ResearchSlowHintSeconds` | float | 2700.000000 | Wave 6 review: the card adds "more researchers make it faster" while the stage would take longer than this at the current rate (0 = never). |
| `LaunchUsers` | float | 1000000.000000 | New AI platform users (version 1) - gained above the most users seen in stage 3 / at the window's start (review fix: an L12 platform has 1.9-3.5M users already, sim3 / log_market; the live total would finish the stage... |
| `LaunchWindowSeconds` | float | 3600.000000 | ... within this many company seconds after stage 3 (plan 5.8: 1M users; wave 5: 60 min). The wave 6 balance had moved to 750k in 90 min against a soft-lock that LaunchDemandShare removes: back to the plan's numbers. |
| `LaunchDemandShare` | float | 1.250000 | Wave 6 review: the launch draws users. While a window is open the AI platform's demand is + this x the user target, plus what its own demand lies below the launch's base (UDCTAgiComponent::GetLaunchDemand), so every w... |
| `VersionScale` | float | 1.600000 | Every version after the first: the targets x this. Wave 6: 2.5 -> 1.6 - the launch target counts users above the stage-3 best, and the L12 demand stops growing (before LaunchDemandShare x2.5 made v3's +6.25M users unr... |
| `ValueBonusPerVersion` | float | 0.020000 | Permanent project value per finished version (+2 %; payout estimate of every new product / update), at most MaxValueBonus in total. |
| `MaxValueBonus` | float | 0.500000 |  |
| `ModelQuality` | float | 3.900000 | Community 1.0.1 (D3, "AGI is weaker than my Gen 6"): the model the run trains (FDCTAIModel::bAgi) takes this quality factor in place of its generation's (Gen 6: 2.03). Its size / data bonus, the training luck and the... |
| `ModelSpeed` | float | 1.800000 | D3: the AGI model's speed (flat: the run's Large size does not slow it). Round 2 (models2): 1.2 -> 1.8 = x1.44 the fastest Gen 6 (Small, 1.14 x 1.10 = 1.25). |

### DCTArcadeSettings

Arcade machine (Project Settings -> Game -> DCT Arcade) - every number of the decoration's games in one place (user 2026-10-10: "an der Arcade-Maschine ein Singleplayer-Game wie dieses kein-Internet-Dino-Spiel und Pong 1 gegen 1 und solche Sachen"). ADCTArcadeMachine: E seats the player (player 1), the view moves in front of the screen and the menu offers DINO RUN, PONG and SNAKE. The singlepla...

| Field | Type | Default | What it does |
|---|---|---|---|
| `ReleaseDistance` | float | 300.000000 | A seated player farther away from the machine loses the seat (pushed away, teleported). Never less than the look reach + 1.5 m. |
| `IdleTimeoutSeconds` | float | 120.000000 | No key pressed this long: the player's machine leaves the arcade by itself (the seat is free again). |
| `IdleWarningSeconds` | float | 10.000000 | "Still there? Leaving in 8" this long before the idle timeout. |
| `ServerIdleSlackSeconds` | float | 30.000000 | Server fallback: no message from a seated player for IdleTimeoutSeconds + this frees the seat (a hung client). |
| `KeepAliveSeconds` | float | 10.000000 | A playing player's machine tells the server it is still there at least this often (only after a key press). |
| `OpenWaitSeconds` | float | 5.000000 | The player's machine waits this long for the server's seat to show up before it gives up (closes the arcade view). |
| `MaxHighscores` | int | 5 | Entries per highscore table (DINO RUN, SNAKE) and machine. |
| `MaxNameLength` | int | 12 | Player names in the highscore tables are cut to this many characters. |
| `ScoreTimeSlack` | float | 3.000000 | Highscore check: the server allows the fastest possible score rate x (its game time + this) (the start message travels a while). |
| `IdleNetRate` | float | 1.000000 | Machine updates per second while nobody plays (decoration default). |
| `SeatedNetRate` | float | 2.000000 | While someone sits at the machine (the spectator line with the live score). |
| `VersusNetRate` | float | 30.000000 | While a PONG 1 vs 1 match runs: the paddles (a new flight of the ball, a point, a phase go out at once). |
| `PaddleSendRate` | float | 60.000000 | A versus player's machine sends its paddle at most this often (unreliable, stamped with its view time). The server keeps these reports: besides the picture they decide timeouts and refused contacts and bound how far a... |
| `ClockPingRate` | float | 2.000000 | A client measures the arcade clock (the server's real seconds) this often while it plays or watches a 1 vs 1 (the first pings faster). |
| `ScoreSendRate` | float | 2.000000 | The live score of a singleplayer game goes to the server (spectators) at most this often. |
| `bUseViewCamera` | bool | True | While playing, the camera moves in front of the screen (off: the first-person view stays, movement is locked either way). |
| `CameraBlendTime` | float | 0.500000 | Camera blend to the screen and back. |
| `ViewDistance` | float | 72.000000 | Camera distance in front of the screen glass (72 cm at 60 deg: the 4:3 screen fills the height of a 16:9 view, the bezel shows). |
| `ViewHeight` | float | 0 | Camera height above the screen center. |
| `ViewLookHeight` | float | 0 | The camera looks at this point above the screen center. |
| `ViewFieldOfView` | float | 60.000000 |  |
| `bHideOwnPawn` | bool | True | The own bean is hidden locally while the camera is at the screen (it would stand in the picture). |
| `ScreenResolution` | FIntPoint | (list / struct) | Render size of the world screen (4:3; the world size stays 54 x 40.5 cm, the games draw on a 320 x 240 grid scaled into it). |
| `RemoteRedrawRate` | float | 4.000000 | Redraws per second of the attract mode / spectator line (the seated player's machine redraws every frame). |
| `VersusRedrawRate` | float | 30.000000 | Spectators of a running PONG 1 vs 1 closer than VersusRedrawDistance see it at this rate. |
| `VersusRedrawDistance` | float | 800.000000 |  |
| `VersusCloseRedrawRate` | float | 60.000000 | Spectators right next to a running 1 vs 1 (closer than VersusCloseRedrawDistance) see it at this rate (a fast ball stays smooth). |
| `VersusCloseRedrawDistance` | float | 400.000000 |  |
| `MaxDrawDistance` | float | 1500.000000 | Farther away the screen redraws only every 5 s (DCTArcadeMachinePrivate::FarRedrawSeconds), so it never stays black. |
| `bScanlines` | bool | True | CRT scanlines over the picture. |
| `ScanlineStrength` | float | 0.220000 |  |
| `bGlow` | bool | True | Soft phosphor glow around titles, the runner, the ball. |
| `AttractPageSeconds` | float | 6.000000 | Attract mode (nobody plays): title / DINO RUN highscores / PONG demo / SNAKE highscores, this long each. |
| `BackgroundColor` | FLinearColor | (list / struct) |  |
| `PrimaryColor` | FLinearColor | (list / struct) | Main phosphor (green): runner, snake, paddles, menu. |
| `SecondaryColor` | FLinearColor | (list / struct) | Amber: titles, scores, food. |
| `AccentColor` | FLinearColor | (list / struct) | Cyan: the ball, the cursor, highlights. |
| `DangerColor` | FLinearColor | (list / struct) | Game over, the CPU, warnings. |
| `DinoGravity` | float | 1800.000000 | Arcade pixels per second squared. |
| `DinoJumpSpeed` | float | 560.000000 | Take-off speed of a full jump (560 with 1800 gravity: 87 px high, 0.62 s in the air). |
| `DinoJumpCutSpeed` | float | 300.000000 | Letting go of jump early cuts the climb to this speed (a tap: 300 = a 25 px hop, enough for one small cactus). |
| `DinoFastFallScale` | float | 3.000000 | Holding down in the air falls this much faster. |
| `DinoJumpBufferSeconds` | float | 0.100000 | A jump pressed this long before landing still jumps. |
| `DinoStartSpeed` | float | 160.000000 | Run speed at the start and at most (arcade pixels per second; the screen is 320 wide). |
| `DinoMaxSpeed` | float | 330.000000 |  |
| `DinoAcceleration` | float | 3.000000 | Speed gained per second of running. |
| `DinoScorePerPixel` | float | 0.060000 | Score per pixel run (0.06: about 10 points a second at the start). |
| `DinoBirdMinScore` | int | 300 | Birds join the cacti from this score on. |
| `DinoBirdChance` | float | 0.300000 |  |
| `DinoMinGapSeconds` | float | 0.700000 | Gap after an obstacle in seconds of running (random between both). |
| `DinoMaxGapSeconds` | float | 1.500000 |  |
| `DinoRestartDelay` | float | 0.500000 | After a crash, jump restarts only after this long (a late jump press must not restart at once). |
| `SnakeStartStepSeconds` | float | 0.140000 | Time per move at the start ... |
| `SnakeMinStepSeconds` | float | 0.060000 | ... and at most this fast. |
| `SnakeStepDecrease` | float | 0.004000 | Every food makes a move this much shorter. |
| `SnakePointsPerFood` | int | 10 |  |
| `SnakeGrowPerFood` | int | 1 | Cells the snake grows per food. |
| `SnakeRestartDelay` | float | 0.400000 |  |
| `PongPointsToWin` | int | 7 | First to this many points wins. |
| `PongBallStartSpeed` | float | 150.000000 |  |
| `PongBallSpeedUp` | float | 10.000000 | Every paddle hit makes the ball this much faster ... |
| `PongBallMaxSpeed` | float | 320.000000 | ... up to this. |
| `PongPaddleSpeed` | float | 270.000000 | Faster than the steepest ball climbs (PongBallMaxSpeed x sin(PongMaxBounceAngle) = 245): every ball can be reached in time. |
| `PongPaddleHeight` | float | 32.000000 |  |
| `PongMaxBounceAngle` | float | 50.000000 | A hit at the very end of the paddle sends the ball off at this angle (the middle: straight). |
| `PongHitForgiveness` | float | 2.000000 | A ball this close past the paddle's end still counts as a hit (arcade pixels; the drawn ball and paddle almost touch). The contact is tested while the ball passes the paddle (face to back), so a paddle moved onto a ba... |
| `PongServeDelay` | float | 1.000000 | Pause before the ball is served (after a point). |
| `PongCountdownSeconds` | float | 3.000000 | "3 - 2 - 1" before the first serve. |
| `PongCpuReaction` | float | 0.120000 | The CPU re-aims this often (its reaction delay; a little random around it). |
| `PongCpuSpeedFactor` | float | 0.800000 | CPU paddle speed as a share of the player's (0.8 x 270 = 216: the steepest balls are too fast for it). |
| `PongCpuError` | float | 16.000000 | The CPU aims up to this far off (arcade pixels; x 0.6 for a slow ball up to x 1.4 at PongBallMaxSpeed, x 1.3 while it leads by 3, x 0.8 while it trails by 3) - it can be beaten. It also plans where on its paddle it hi... |
| `PongLeaveConfirmSeconds` | float | 2.000000 | In a running 1 vs 1 the first Escape / B only asks ("ESC AGAIN TO LEAVE"); a second one within this time leaves the match. |
| `bPlayer1OnRight` | bool | false | Player 1's paddle on the right. Off (default): the classic layout with player 1 on the left - like the red player 1 joystick of SM_DCT_ArcadeMachine, at Y = +18: the left-hand side for someone standing in front of the... |
| `PongViewMargin` | float | 0.060000 | Every machine shows the 1 vs 1 a little in the past (arcade clock - view delay): while the ball flies to the opponent by about (opponent's ping + own ping) / 2 + this, so the opponent's save is known before the ball r... |
| `PongMaxTimeWarp` | float | 0.200000 | The view delay changes at most this many seconds per second (the ball looks up to 20 % faster / slower meanwhile). |
| `PongViewDelayMax` | float | 0.350000 | The view delay never aims higher than this (a very bad connection waits at the paddle for a moment instead). |
| `PongContactSlack` | float | 0.150000 | The server waits this long (+ half the defender's ping) after the ball passed the defender's paddle for that machine's decision; then it decides itself with the paddle report of that machine nearest the time the ball... |
| `PongContactTimeoutMax` | float | 0.400000 | ... but never longer than this. |
| `PongReportSlack` | float | 0.250000 | Plausibility of a save: the paddle a machine claims for its contact may be at most PongPaddleSpeed x (time to the nearest paddle it sent + this) away from that one (else "refused": the server decides itself). |
| `PongContactPinSeconds` | float | 0.080000 | The other player's paddle is drawn exactly where it hit the ball this long around the hit (the ball visibly touches it). |
| `PongCorrectionSeconds` | float | 0.100000 | A ball that has to move after all (the server decided otherwise) glides there in this time instead of jumping. |
| `WidgetClass` | TSoftClassPtr<UDCTArcadeWidget> | (list / struct) | The local key overlay (WBP_DCT_Arcade if the lead bakes one; the native layout without it). |
| `WidgetZOrder` | int | -1 | Viewport layer of the overlay; -1 = the windows' layer (DA_DCT_UIStyle, ZMenus). DataAI's bubble and the toasts are not drawn meanwhile. |
| `MoveSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Menu cursor moved. |
| `SelectSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Game started from the menu / rematch. |
| `JumpSound` | TSoftObjectPtr<USoundBase> | (list / struct) | The runner jumps / the snake turns. |
| `HitSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Ball on a paddle. |
| `ScoreSound` | TSoftObjectPtr<USoundBase> | (list / struct) | A point in PONG, food in SNAKE. |
| `MilestoneSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Every 100 points in DINO RUN, the start of a match. |
| `LoseSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Crash / lost match. |
| `HighscoreSound` | TSoftObjectPtr<USoundBase> | (list / struct) | New highscore / won match. |

### DCTBladeSettings

1.0 server blades (Docs/Impl_1.0/01_Design.md 5.5; UDCTBladeRegistryComponent): the numbers of the blade rules. Project Settings -> Game -> DCT Blades; every default is set in the constructor (no ini section). The wave 6 balancing pass re-fits them with the sim.

| Field | Type | Default | What it does |
|---|---|---|---|
| `FaultyOutputFactor` | float | 0.750000 | A faulty blade (one part died, FDCTBlade::FailedSlot) delivers this share of its spec (tokens and storage; plan 5.5: "75 %"). |
| `DriveStorageFactor` | int | 4 | Patch 1.0.2 (user: "an HDD 10 TB holds as much in a blade as in a storage rack", picked the all-flash array): a drive in a Storage blade holds this many times its catalog tokens - the sled factor of the all-flash arra... |
| `MatchingRoleBonus` | float | 0.150000 | Firmware role in its matching use: Compute on projects, Inference on the AI platform / cloud (+15 %). |
| `MiningRoleBonus` | float | 0.200000 | Mining firmware in a mainframe in Mining mode: hash rate bonus (+20 %). |
| `WrongRolePenalty` | float | 0.100000 | A role in any other use (-10 %). |
| `MaxBlades` | int | 1000 | Technical ceiling of the blade registry (the registry replicates every blade to every player as one fast array; more than 2048 items break a joining player's first sync, Docs memory dct-net-bunch-limit). The design's... |
| `MaxBlueprints` | int | 24 | Most saved blueprints ("Save as blueprint" at the workbench). |
| `MaxKeepSpares` | int | 8 | Highest "keep N spares" a blueprint can ask the technician for. |
| `MaxBlueprintNameLength` | int | 32 | Longest blueprint name (characters; longer ones are cut). |
| `ComputeColor` | FLinearColor | (list / struct) |  |
| `InferenceColor` | FLinearColor | (list / struct) |  |
| `MiningColor` | FLinearColor | (list / struct) |  |
| `StorageColor` | FLinearColor | (list / struct) |  |
| `FaultyColor` | FLinearColor | (list / struct) | A faulty blade's accent (the bay LED blinks in ADCTMainframe::BayLedFaulty). |

### DCTBotSettings

Maintenance bots (Project Settings -> Game -> DCT Bots; Docs/Automation.md): how many machines one bot looks after, its battery, how it flies, how fast it works, from which level each task is available, what its station holds and draws.

| Field | Type | Default | What it does |
|---|---|---|---|
| `MaxTargets` | int | 16 | Machines one bot can be assigned to (racks, generators, reactors, coolers, water stages, UPS). 1.0.2 (user 2026-12-14, the reviews: "a station serves too few machines"): 16 (was 8). |
| `MaxRange` | float | 2500.000000 | Machines farther away from its station than this cannot be assigned (it is a small drone). |
| `NetworkTaskLevel` | int | 4 | Level from which each task can be switched on (the air filter / network tasks come with the station itself). |
| `LogisticsTaskLevel` | int | 5 | Supply runs (1.0: level 5 with the valves, was 6). |
| `ValvesTaskLevel` | int | 5 | Coolant changes on water + drain lines (chillers, CDUs, liquid-cooled racks' loops). |
| `PowerTaskLevel` | int | 4 | 1.0.2 "Power" (DCTBotTasks::Power: fuel filters, fuses + crank, breakers of turbines / fuel cells / transformers): with the station itself (level 4, like the network task) - the diesel and the gas generator are there... |
| `ReactorTaskLevel` | int | 9 | With the micro reactor (1.0: level 9, DA_DCT_Progression; was 7). |
| `DrivesTaskLevel` | int | 8 | Drive swaps in storage racks (1.0, with the all-flash array: level 8; DCTBotTasks::Drives - the task itself comes with wave 2). |
| `BladesTaskLevel` | int | 11 | Blade hot swaps in mainframes by a bot hub's drones (1.0, with the hub: level 11; DCTBotTasks::Blades - hubs only). |
| `SealedTaskLevel` | int | 11 | 0.9.5 "Sealed loops" (DCTBotTasks::Sealed - hubs only): a bot pulls the restart lever of a tripped Cryo Plant / immersion tank. From this level and with the hub's 6th upgrade (ADCTBotHub::HasSealedLoops). |
| `MagazineTarget` | int | 3 | Supply runs: spares of each kind its tasks need that it keeps in its magazine (it fetches more below that). 1.0.2: 3 (was 2). |
| `CarryMax` | int | 4 | Items it carries on one run (one kind). 1.0.2 (user 2026-12-14): 4 (was 2). |
| `FailedRunPause` | float | 30.000000 | A run that found nothing to do (the chute refused the fee, the stock was gone) waits this long before it tries that run again. |
| `FlightDrainPerSecond` | float | 0.900000 | Battery (0..100): what flying and working cost per second, charging on a powered pad, the charge it needs to start a job. |
| `WorkDrainPerSecond` | float | 0.500000 |  |
| `ChargePerSecond` | float | 3.000000 |  |
| `MinBatteryToStart` | float | 45.000000 |  |
| `CruiseSpeed` | float | 260.000000 | Flight: cruise speed, how fast it climbs / sinks, the height it cruises at (raised over what stands in the way, below the ceiling). |
| `VerticalSpeed` | float | 120.000000 |  |
| `CruiseHeight` | float | 330.000000 |  |
| `WorkDistance` | float | 60.000000 | How far in front of a kit it hovers while it works (its body centre; its prop guards reach 37 cm ahead of that). |
| `StepSeconds` | float | 1.100000 | Seconds per step at a kit (open, swap, close ...) - a bot is steady, not fast. |
| `MagazineSpace` | int | 60 | Station: room in the magazine and the return bin (item volumes like a shelf compartment: fuse 1, fuel filter / resin cartridge 2, air filter 3, coolant canister 6). 1.0.2: 60 each (was 24) - 16 machines, 3 spares of e... |
| `BinSpace` | int | 60 |  |
| `ChargingKW` | float | 0.600000 | Electrical kW the station draws while its bot charges / while it rests. |
| `IdleKW` | float | 0.050000 |  |
| `HubDrones` | int | 5 | Drones a new hub comes with and the ones upgrade 1 adds. fixes7 (user 2026-11-30): 5 + 2 (was 3 + 2 and a ground bot). fixes8 (user 2026-12-01, "the hub must be much more than a bot station"): 8 + 4; fixes8 v3 (user 2... |
| `HubDronesUpgrade` | int | 3 |  |
| `HubMaxTargets` | int | 64 | fixes7 (user 2026-11-30, "like a bot station"): machines one hub can be assigned to (its machine list; a bot station has MaxTargets). Within its range, each machine to one station or hub only. fixes8 (user 2026-12-01,... |
| `HubDroneSpeedFactor` | float | 1.150000 | fixes7 (user 2026-11-30, "a bit faster"): a hub's drones fly this many times as fast as a station's (cruise and climb). |
| `HubQuickHandsFactor` | float | 0.600000 | fixes7 (user 2026-12-01, "faster work at the machine" instead of more items per run): upgrade 5 (was "+1 ground bot") - its drones' steps at a machine (open, swap, close, restart ...) take this share of StepSeconds. |
| `HubRange` | float | 4000.000000 | Its range (a bot station's is MaxRange) and the range after upgrade 2. |
| `HubRangeUpgraded` | float | 6000.000000 |  |
| `HubFastChargeFactor` | float | 2.500000 | Upgrade 3 (fast charge): its bots charge this many times as fast. |
| `HubMagazineSpace` | int | 480 | Room in the hub's magazine and return bin (item volumes: air filter 3 - 480 holds 160 filters). fixes8: doubled (was 240 / 120) for 64 machines - a dozen spares of every kind its machines use fit at once (it goes by t... |
| `HubBinSpace` | int | 240 |  |
| `HubMagazineTarget` | int | 6 | Supply runs: spares of each kind the hub keeps in its magazine (its machines' parts and consumables; a station keeps MagazineTarget) - at least one per drone (fixes7: every drone can swap at once). |
| `HubBladeTarget` | int | 2 | Supply runs: healthy spare blades of each size the hub keeps in its magazine (the sizes in the bays of the mainframes it swaps blades at). Its drones fetch them from the supply shelves, where the technicians put the b... |
| `HubTargetsRefreshSeconds` | float | 3.000000 | The hub's cache of the machines it looks after (resolved kits) is built again this often (and at once when its list / tasks change). |
| `HubPalletCrates` | int | 8 | Crates its pallet bay takes (the model has 4 places, 2 layers) and how fast it unpacks one item into the magazine. |
| `PalletUnpackSeconds` | float | 0.500000 |  |
| `PredictiveFilterWear` | float | 0.600000 | Upgrade 4 (predictive maintenance): a clean rack air filter whose hidden wear (ADCTServerRack::GetAirFilterWear: 1 = its average life) has reached this is swapped before it clogs; a consumable is brought at this many... |
| `PredictiveConsumableFactor` | float | 1.750000 |  |
| `HubUpgradeCosts` | TArray | (list / struct) | Upgrade prices 1-6 (+2 drones, range, fast charge, predictive maintenance, quick hands (fixes7; was +1 ground bot, same price); wave 6 balance: 2 / 1.5 / 2 / 3 / 4M; 0.9.5: 6 = sealed loops, 3M). |
| `HubIdleKW` | float | 0.200000 | Electrical kW a hub draws at rest; each charging bot adds ChargingKW. |
| `HubCruiseStep` | float | 18.000000 | Its drones cruise this much higher per pad (they leave the deck one above the other; fixes8 v3: 8 drones - 7 steps of 18 cm, 126 over the first one, under the halls' ceilings, which clamp it anyway). |
| `HubReturnAtFill` | float | 0.500000 | 0.9.9 (fixes6 B): from this share of its return bin used (with what its bots bring back), a drone of a hub takes old parts to the returns chute before any other job (the bin never fills up and stops the jobs that brin... |
| `HubUrgentReturnDrones` | int | 2 | fixes7 (user 2026-11-30, "they do not work in parallel"): drones of one hub on such an urgent returns run at once while its bin is full. fixes8 v3: 2 for its 5-8 drones. |
| `RotorSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Sounds: rotors (loop with the parameter Speed 0..1), take off / land, a step at a kit. |
| `StepSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `DockSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |

### DCTBreakdownSettings

Incidents of generators, pumps and racks (Project Settings -> Game -> DCT Breakdowns) - every number of the system in one place. Sporadic incidents, no wear (user wish 2026-10-08: not from a condition %, just now and then; server, UDCTInfrastructureComponent:: Simulate, mirrored by Scripts/econ/rules_final.py tick_wear): - A running generator / pump has an incident on average every MeanMinutesB...

| Field | Type | Default | What it does |
|---|---|---|---|
| `bEnabled` | bool | True | Machines and racks have incidents at all. |
| `MeanMinutesBetweenIncidents` | float | 14.000000 | A running generator / pump has an incident on average every this many minutes (random, x its reliability; no wear). |
| `OverloadIncidentMultiplier` | float | 1.500000 | Incidents come this many times as often while the racks behind a machine demand more than it delivers (overloaded). 1.0.0 value 1.5 (1.0.1 round 3 had 2, round 4 back to 1.5 - user: never more often than 1.0.0). |
| `bLoadScaledIncidents` | bool | True | 1.0.1 round 3 (user: "Generatoren und Cooling-Dinger gehen zu schnell kaputt, das sollte von deren Auslastung mehr abhängig gemacht werden"): a machine's incident chance follows its load (demand / what it delivers): x... |
| `FullLoadRatio` | float | 1.000000 | The load at which a machine has exactly the base chance (MeanMinutesBetweenIncidents x its reliability = the 1.0.0 chance). Round 4: 1 (was 0.8). |
| `LoadIncidentExponent` | float | 2.000000 | How strongly the chance follows the load (2: half the load, a quarter of the incidents). |
| `IdleLoadIncidentFactor` | float | 0.050000 | A machine with (almost) nothing to do: still this share of the base chance - almost never. |
| `MaxLoadIncidentFactor` | float | 1.000000 | The most a machine at or near full load gets (not overloaded; overloaded: OverloadIncidentMultiplier). Round 4: 1 = the 1.0.0 chance (was 1.5). |
| `WarningCapacityShare` | float | 0.850000 | A machine that needs a service "sputters": it delivers this share of its capacity until it is serviced. |
| `SuddenFailureShare` | float | 0.250000 | Share of the incidents that break the machine at once, without a warning (never closer than MinSecondsBetweenFailures). |
| `BrokenSellShare` | float | 0.400000 | Selling a machine that is broken down pays this share of its value, one that needs a service this share (playtest 2026-11-07: selling and buying anew for the full price was cheaper than repairing it). Healthy machines... |
| `ServiceSellShare` | float | 0.700000 |  |
| `FastFixSeconds` | float | 90.000000 | Fast fix: an incident handled within this time pays the company FastFixRevenueSeconds of its revenue (at least FastFixMinimum), whoever fixes it (playtest 2026-11-07: "nur auf Geld warten, nix selbst dagegen machen").... |
| `FastFixRevenueSeconds` | float | 8.000000 |  |
| `FastFixMinimum` | int | 40 |  |
| `WarningToFailureSeconds` | FVector2D | (list / struct) | A machine that needs a service and is left alone breaks down after this time (random in this range, at least MinWarningSeconds). |
| `DeviceReliability` | TArray | (list / struct) | Per machine type: how much rarer its incidents are (gas generator / chiller: higher-end, more reliable). |
| `bRackOutages` | bool | True | Racks lose their network now and then. |
| `RackMeanMinutesBetweenOutages` | float | 36.000000 | A running rack loses its network on average every this many minutes (random). |
| `MinSecondsBetweenRackOutages` | float | 120.000000 | Company-wide minimum time between two rack outages (on top of the incident gap, which they share with the machines). |
| `RackRestartHoldSeconds` | float | 2.000000 | Hold E this long on the rack to restart its network. |
| `RackBootSeconds` | float | 6.000000 | After the restart the rack boots this long before it works again. |
| `RackGraceSeconds` | float | 240.000000 | The same rack never loses its network again within this time after it was built or restarted. |
| `SessionGraceSeconds` | float | 120.000000 | No new incident within this time after the game started / a save was loaded. |
| `bWaitForFirstProject` | bool | True | No incidents before the company's first product went live (tutorial) + FirstProductGraceSeconds. |
| `FirstProductGraceSeconds` | float | 90.000000 | Quiet time after the first product went live (a loaded company: after the load). |
| `MinSecondsBetweenIncidents` | float | 60.000000 | Company-wide minimum time between two new incidents (warnings or breakdowns), solo. |
| `IncidentGapScalePerExtraPlayer` | float | 0.250000 | Co-op: the incident gap is divided by 1 + this x (players - 1) (more hands, more chores). |
| `MinSecondsBetweenFailures` | float | 200.000000 | Company-wide minimum time between two breakdowns. |
| `MinWarningSeconds` | float | 120.000000 | A machine needs a service at least this long before it can break down (time to walk there and service it). |
| `DeviceGraceSeconds` | float | 240.000000 | The same machine has no new incident within this time after it was built, serviced or restarted. |
| `MaxOpenIncidents` | int | 5 | Machines / racks that need attention (needs a service, broken, network outage) at the same time at most (solo). |
| `ExtraOpenIncidentsPerExtraPlayer` | int | 1 | Co-op: this many more open incidents per extra player ... |
| `MaxOpenIncidentsCap` | int | 8 | ... but never more than this. |
| `DeviceIncidentTargetSeconds` | float | 300.000000 | 1.0.2 review round (user 2026-12-14: "bei großen Anlagen eher alle 5 Minuten", not growing with the rack count): two families share a company-wide floor each - machine incidents (generators, coolers, ...) and rack eve... |
| `RackEventTargetSeconds` | float | 300.000000 |  |
| `PacingFromRacks` | int | 10 | The family floors grow in with the company (early game as before): no floor up to PacingFromRacks running racks (compute + storage), the full target from PacingFullRacks on, in between a share of it. |
| `PacingFullRacks` | int | 16 |  |
| `bBladesInRackEvents` | bool | True | Mainframe blade failures count as rack events (share their floor; their own MinSecondsBetweenBladeFailures applies too). |
| `ServiceHoldSeconds` | float | 2.000000 | Hold E this long on a machine that needs a service. |
| `RestartHoldSeconds` | float | 1.500000 | Hold E this long on a broken machine to restart it. |
| `StartupSeconds` | float | 4.000000 | After a restart the machine ramps from StartupCapacityShare to full capacity within this time. |
| `StartupCapacityShare` | float | 0.300000 |  |
| `RepairRaceGraceSeconds` | float | 0.500000 | Co-op: two players hold E on the same machine and one finishes first - the other's hold completes on a machine that needs nothing any more. For the longest hold time + this many seconds after a repair / network restar... |
| `CoolantDrainSeconds` | float | 5.000000 | Coolant: seconds the drain valve needs to empty a full loop, and the fill valve to fill an empty one. |
| `CoolantFillSeconds` | float | 7.000000 |  |
| `CoolantBand` | FVector2D | (list / struct) | Coolant: the green band on the sight glass (share of full). The fill valve has to be closed with the level inside it. |
| `CoolantNormalLevel` | float | 0.720000 | Coolant level of a running loop, of a dirty one (needs a service) and of one that ran dry (broken). |
| `CoolantDirtyLevel` | float | 0.700000 |  |
| `CoolantDryLevel` | float | 0.120000 |  |
| `BleedHoldSeconds` | float | 2.000000 | Coolant: hold E this long on the bleed valve (air out). |
| `CrankHoldSeconds` | float | 1.500000 | Generator: hold E this long on the start button to crank the engine. |
| `ExtractHoldSeconds` | float | 1.000000 | Hold E this long with empty hands on a part of a running machine to take it out (fuse, fuel filter, resin cartridge, rack air filter) or to pull its breaker / lever down: the machine stops until the part is back (Docs... |
| `SyncPeriodSeconds` | float | 1.800000 | Rack: one round of the running light over the six sync LEDs. |
| `SyncToleranceSeconds` | float | 0.100000 | Rack: reset counts this many seconds before / after the light is on the green LED (on top of half the player's ping). |
| `ValveTurnSeconds` | float | 0.450000 | Holding E on a valve wheel turns it open in this time; it stays open while E is held and springs shut when let go. |
| `LeverPullSeconds` | float | 0.500000 | Holding E on the restart lever pushes it up in this time. |
| `NextStepHintStencil` | int | 3 | The part of the next step gets an outline while the player looks at the machine (outline colours: 1 orange, 2 blue, 3 green, 4 red). |
| `HoverStencil` | int | 1 | Outline of the kit part the player aims at (when E does something there or says why not). |
| `AutoSwapSeconds` | float | 6.000000 | Gas generator: its fuse magazine swaps a blown fuse in this time (the machine is down meanwhile). |
| `AutoResetSeconds` | float | 20.000000 | Micro reactor: its breaker resets itself after this time. |
| `AutoFlushSeconds` | float | 24.000000 | CDU on the water main and the sewer: the automatic coolant change takes this long (it sputters meanwhile). |
| `PourHoldSeconds` | float | 2.500000 | Pouring a fresh canister into the filler: hold this long. |
| `ConnectHoldSeconds` | float | 1.500000 | Connecting a cooler to the water main / the sewer (once): hold this long. |
| `BreakerPullSeconds` | float | 0.600000 | Gas turbine: pushing the tripped breaker back up takes this long while held (pushing the mouse up is faster). |
| `bRackAirFilters` | bool | True |  |
| `RackFilterMeanMinutes` | float | 40.000000 | A running rack's filter clogs on average every this many minutes (x the rack's tier: T2 0.85, T3 0.7, T4 0.5 as often; T5 has none). |
| `MinSecondsBetweenFilterClogs` | float | 120.000000 | Company-wide gap between two clogged filters (the director's own gaps apply too). |
| `RackFilterGraceSeconds` | float | 240.000000 | A new filter keeps clean at least this long. |
| `RackFilterWearShape` | float | 2.000000 | 1.0 (the bot hub's predictive maintenance needs a "due soon", ADCTServerRack::GetAirFilterWear): a filter wears - past its grace the clog chance grows with its age (a Weibull hazard of this shape with the same average... |
| `CloggedFilterCoolingShare` | float | 0.600000 | A clogged filter: the rack gets this share of its cooling (it throttles until the filter is changed). |
| `LiquidRackFromTier` | int | 4 | Racks of this tier and up are liquid-cooled: no air filter, a cooling loop on their back that needs a water line and a drain line (without both they run like a rack without cooling); now and then its coolant fouls and... |
| `RackLoopMeanMinutes` | float | 32.000000 | A running liquid-cooled rack's loop fouls on average every this many minutes on tap water (better water: x its incident factor). |
| `MinSecondsBetweenLoopFouls` | float | 120.000000 | Company-wide gap between two fouled loops (the director's own gaps apply too). |
| `RackLoopGraceSeconds` | float | 240.000000 | A flushed loop stays clean at least this long. |
| `FouledLoopCoolingShare` | float | 0.600000 | A fouled loop: the rack gets this share of its cooling (it throttles until the loop is flushed). |
| `bDriveFailures` | bool | True | Drives in running storage racks fail now and then (swapped by hand / by a bot with the Drives task). |
| `DriveMeanMinutes` | float | 480.000000 | A drive of fail weight 1 (an HDD; FDCTHardwarePart::FailWeight: SSD 0.3, NVMe 0.1) fails on average every this many minutes while its rack runs - a rack of 12 HDDs every 40 minutes at 480. |
| `MinSecondsBetweenDriveFailures` | float | 180.000000 | Company-wide gap between two failed drives (the director's own gaps apply too). |
| `DriveGraceSeconds` | float | 180.000000 | A storage rack built / with a drive just failed / swapped: no (further) drive fails in it this long. |
| `ServiceReach` | float | 450.000000 | The server runs a step only for a player this close to the part (the aim is the client's; cm). |
| `WrapTurnSeconds` | float | 1.100000 | Cable patch: holding E turns the tape roll once around the cable in this time (one wrap). |
| `CleanCoolantColor` | FLinearColor | (list / struct) | Looks: clean / dirty coolant, a clogged filter, a blown fuse. |
| `DirtyCoolantColor` | FLinearColor | (list / struct) |  |
| `DirtyFilterColor` | FLinearColor | (list / struct) |  |
| `BlownFuseColor` | FLinearColor | (list / struct) |  |
| `CloggedAirFilterColor` | FLinearColor | (list / struct) | Tint of a clogged rack air filter. |
| `CoolantStreamEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Effects: the coolant stream out of the drain / into the funnel, sparks of a wrong wire or a missed reset, air hissing out. |
| `SparkEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) |  |
| `HissEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | A short puff of steam when the air is out (one burst - it must end by itself, it is not attached to the machine). |
| `BleedSteamEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Steam out of the bleed valve while the local player holds it (attached to the valve, stopped on release). |
| `HatchOpenSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Sounds of the steps (at the part). |
| `HatchCloseSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `PartOutSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `PartInSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `ZapSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `ValveSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `HissSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `SwitchSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `ButtonSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `CrankSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `TapeSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `FailStepSound` | TSoftObjectPtr<USoundBase> | (list / struct) | A step that was not possible (wrong terminal, out of sync, not yet). |
| `bCableDamage` | bool | false | Laid cables get damaged now and then: a spot sparks / leaks / drops packets; patch it at the spot. 1.0.2 review round (user 2026-12-14: "Kabelschäden komplett raus"): off - the director never damages a cable, and a da... |
| `CableDamageMeanMinutes` | float | 12.000000 | Company-wide: on average one damaged cable every this many minutes while racks run (the director's gaps apply). With bCableRiskByLayout (1.0.1) the most it gets (= the 1.0.0 rate) - a hall where cables cross each othe... |
| `bCableRiskByLayout` | bool | True | 1.0.1 round 3 (user: "Kabel gehen aktuell zu oft kaputt, das sollte von der Länge der Kabel und davon, wie viele andere Kabel die kreuzen, abhängig sein"): every rack cable that can be damaged (power / air / network,... |
| `CableRiskReferenceMinutes` | float | 1200.000000 | A weight-1 cable (10 m on the floor, no crossing that counts) is damaged on average every this many minutes. Round 4: 1200 (was 600). |
| `CableRiskReferenceMetres` | float | 10.000000 | Floor length (m) of a weight-1 cable. |
| `CableRiskMinLengthFactor` | float | 0.500000 | Length factor of a short cable (round 4: 0.5, was 0.25 - short crossing cables in a garage count as much as 5 m ones). |
| `CableRiskMaxLengthFactor` | float | 2.000000 | Length factor of a very long cable (round 4: 2, was 3 - length counts less than crossings). |
| `CableRiskPerCrossing` | float | 16.000000 | Every crossing with another cable (or itself) beyond CableRiskFreeCrossings adds this to the factor 1 (round 4: 16, was 0.5). |
| `CableRiskMaxCrossings` | int | 6 |  |
| `CableRiskFreeCrossings` | int | 1 | Round 4: this many crossings per cable don't count (one crossing is often unavoidable; cables that cross again and again are the risk). 0 = every crossing counts (round 3). |
| `CableRiskRefreshSeconds` | float | 10.000000 | The risk table (UDCTCableRiskSubsystem) is worked out again after a cable / tray change, and at least this often (splitter upgrades). |
| `CableDamageMinLength` | float | 250.000000 | Only cables at least this long are damaged, never closer than CableDamageSocketClearance to a socket. |
| `CableDamageSocketClearance` | float | 80.000000 |  |
| `DamagedCableShare` | float | 0.850000 | A damaged cable still works, at this share (power / cooling / the rack's work over a lossy network cable). |
| `CableDamageToCutSeconds` | FVector2D | (list / struct) | Left alone it is cut after this time (random in the range): the rack loses that supply until the cable is patched. |
| `CableCutHoldSeconds` | float | 1.000000 | Patching: hold E on the damage this long to cut it out; the wraps: WrapTurnSeconds (Service). |
| `CableWraps` | int | 3 |  |
| `IdleSeconds` | float | 40.000000 | Nothing open for this long (playtest 2026-11-07: whatever the players do meanwhile): the director gets busier. |
| `IdleIncidentMultiplier` | float | 5.000000 | ... incidents come this many times as often then ... |
| `IdleMinSecondsBetweenIncidents` | float | 30.000000 | ... and the gap between two new incidents shrinks to this. |
| `MaxQuietSeconds` | float | 90.000000 | Never nothing to do (playtest 2026-11-07): nothing open for this long and something can have an incident - the director starts one, at random. A small company waits MaxQuietSecondsFewRacks, from QuietFullRacks racks o... |
| `MaxQuietSecondsFewRacks` | float | 360.000000 |  |
| `QuietFullRacks` | int | 12 |  |
| `bWeightedQuietPick` | bool | True | 1.0.1 round 3: the incident a quiet company gets is picked by how likely each candidate is right now (its chance per second: load of a machine, risk weight of the cables, ...) instead of every candidate alike - a ligh... |
| `PowerFailureEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Broken generator: black smoke at the exhaust (User.SpawnRate). |
| `CoolingFailureEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Broken pump / chiller: steam leak at the vent (User.SpawnRate). |
| `FailureEffectRate` | FVector2D | (list / struct) | Spawn rate of the failure effect: X while it needs a service (occasional puffs), Y while broken. |
| `SparkInterval` | FVector2D | (list / struct) | Seconds between two spark bursts at the cable socket of a broken machine (random in this range). |
| `AlarmLightColor` | FLinearColor | (list / struct) | Warning light on a broken machine. |
| `AlarmLightIntensity` | float | 30.000000 | Brightness of the warning light (candela) at the peak of its pulse. |
| `BlinkRate` | float | 1.600000 | Pulses per second of the warning light / blinks of the status LED and text. |
| `WarningColor` | FLinearColor | (list / struct) | Status LED of a machine that needs a service. |
| `FailureColor` | FLinearColor | (list / struct) | Status LED / text of a broken or overloaded machine. |
| `FailSound` | TSoftObjectPtr<USoundBase> | (list / struct) | The machine breaks down. |
| `AlarmSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Repeated alarm while it is broken (AlarmRepeats times, AlarmInterval apart). |
| `AlarmInterval` | float | 5.000000 |  |
| `AlarmRepeats` | int | 3 |  |
| `WarningSound` | TSoftObjectPtr<USoundBase> | (list / struct) | The machine starts to need a service. |
| `ServiceSound` | TSoftObjectPtr<USoundBase> | (list / struct) | A player serviced it. |
| `RestartSound` | TSoftObjectPtr<USoundBase> | (list / struct) | A player restarted it. |

### DCTBuildActionSettings

Project Settings -> Game -> DCT Build Actions: building without a build mode (user 2026-10-10: the build mode is gone). Looking at something built: G picks it up (moving is free), holding X sells it for what was paid, U upgrades a rack, E uses it as before. The keyboard keys are remappable in Settings -> Controls; the gamepad buttons are here. No ini entries: the C++ defaults count.

| Field | Type | Default | What it does |
|---|---|---|---|
| `LookReach` | float | 400.000000 | THE reach for everything the player does to what they look at (user 2026-10-10: E had 250 cm, G / X / U 400 - "bitte mach das auch konstant"): E (prompt, outline, every interactable incl. the flatscreen), the cable so... |
| `LookRefreshInterval` | float | 0.100000 | How often the aimed thing is checked for the key row (may it be moved / sold / upgraded, the refund). |
| `bShowLookHints` | bool | True | Key row under the interaction prompt ("[G] Move · [X] Hold to sell (+$2,000) · [U] Upgrade to ..."). |
| `SellHoldSeconds` | float | 0.400000 | X has to be held this long to sell (a bar fills in the key row; letting go or looking away cancels). 0 = sells on the press. |
| `bToastOnSell` | bool | True | Toast after a sale ("Sold Cooling pump (+$1,200)"). |
| `bGrabKeyPutsDown` | bool | True | G while holding something puts it down (like the left mouse button / RT). |
| `bNoInteractionWhileHolding` | bool | True | No interaction prompt, E or machine outline while holding something (the original stays invisible at its old place until put down). |
| `GrabGamepadKey` | FKey | (list / struct) | Gamepad: pick up / put down (Y). |
| `SellGamepadKey` | FKey | (list / struct) | Gamepad: hold to sell (D-pad down; also removes a hovered cable point). |
| `UpgradeGamepadKey` | FKey | (list / struct) | Gamepad: upgrade the aimed rack (D-pad right). |

### DCTBuildStatsSettings

Project Settings -> Game -> DCT Build Stats.

| Field | Type | Default | What it does |
|---|---|---|---|
| `Table` | TSoftObjectPtr<UDCTBuildStatsTable> | (list / struct) |  |

### DCTCableSettings

Cable laying and the cable editor (Project Settings -> Game -> DCT Cables). Players can pin a carried cable to the floor (cable points) and later move, insert and remove the points of every laid cable in the cable editor; between two points the cable runs straight when nothing is in the way, otherwise around it (pathfinding).

| Field | Type | Default | What it does |
|---|---|---|---|
| `MaxPoints` | int | 64 | Cable points per cable (a laid cable stores every corner of its way). |
| `PointReach` | float | 900.000000 | How far from the player a cable point may be pinned (the aim on the floor), and how near an edit of a laid cable must be: what it changes (DCTCableEdit::IsEditInReach - the server and the cable tool's preview). |
| `MinPointDistance` | float | 10.000000 | Points closer than this to each other are merged into one (dropping a corner onto its neighbour removes the kink; UDCTCableRouteComponent::NormalizeCorners - on the build grid: the same cell). |
| `TrayLevelHeights` | TArray | (list / struct) | Heights above the floor of the cable tray levels (level 1, 2, ...; level 0 = the floor): where the cables lie in a tray of that level. Level 1 runs above the racks with their monitors (2.46 m) and through the garage d... |
| `TrayCapacity` | int | 8 | Capacity of one tray cell (25 cm of tray) in cable units: a power or network cable takes 1, a cooling hose HoseUnits. |
| `HoseUnits` | int | 2 |  |
| `ShelfLevelHeights` | TArray | (list / struct) | Height above the floor of the three shelf levels (bottom, middle, top: where the cables lie - the rung tops). They come after the tray levels (level 1 + TrayLevelHeights.Num() = the bottom one). Stored cable points fi... |
| `WallShelfHeights` | TArray | (list / struct) | Wall cable shelves (ADCTWallShelf, Docs/Cables.md "Wandregal"): height of a piece's bottom above the floor per mount height (low, high) - its three levels lie ShelfLevelHeights above it. They are levels of their own a... |
| `MaxWallShelfGap` | float | 11.000000 | A wall cable shelf hangs on a wall at most this far behind its cells (a self-built wall stands in the middle of its own cell). |
| `ShelfLaneWidth` | float | 20.000000 | Width of one shelf level: cables side by side (diameters + BundleGap) up to this - the bottom row of the level. |
| `ShelfMaxRows` | int | 3 | ToFix6 (2026-12-08, user: "mehr Kabel drauf ... so 6er Pyramide beim Air"): a full row on a shelf level is not the end - further cables lie in the grooves of the row below, a pyramid (3 air ducts, 2 on them, 1 on top... |
| `ShelfLevelClearance` | float | 13.000000 | Free height above the bottom and the middle level (the next level's rungs; the top one is open): cables entering across a level may cross over the others there only as long as both fit under it (unless there is no oth... |
| `ShelfFaceGap` | float | 1.500000 | A cable climbing onto a shelf level runs this far clear of the shelf's face. |
| `ShelfRampBelow` | float | 20.000000 | Levels lower than this are reached on a ramp (slope RampSlope) instead of a vertical climb. |
| `FloorStepCost` | float | 1.000000 | Cost of a floor cell nobody lies in yet. |
| `BundleStepCost` | float | 0.500000 | Cost of a floor cell along cables that lie there already (joins the bundle): below FloorStepCost, so cables gather in bundles. |
| `CrossCost` | float | 3.000000 | Extra cost of a cell where other cables run across the way (one goes over the others there, thin over thick). Not too high: a clean crossing looks better than a long way around the racks. |
| `EndCellCost` | float | 6.000000 | Extra cost of a cell where another cable comes down to its socket (going past there would mean lying on it). |
| `SocketCellCost` | float | 15.000000 | Extra cost of a cell right in front of a socket of some device (where its cable comes down; nothing may be built there): the ways keep the sockets' exits free, so cables plugged in later do not have to land on others.... |
| `SocketTurnCost` | float | 12.000000 | Extra cost of turning right in front of a socket: a cable leaves its socket straight for one more cell before it turns (and comes into the other one straight), so it does not wind in front of the sockets. Only where n... |
| `FloorLaneWidth` | float | 22.000000 | Width of a lane: cables side by side (diameters + BundleGap) up to this; a full lane takes a further cable only where there is no other way (the bundle is wider than the lane there then - "no way" is for solid things). |
| `InterferenceCost` | float | 0 | Extra cost of a cell where a network cable would run alongside a power cable (or the other way round); 0 = they may share bundles. |
| `RiseCost` | float | 1.000000 | Cost of going up into / down out of a tray (plus the height, see RiseLengthWeight). |
| `RiseLengthWeight` | float | 0.200000 | Cost per cell length of height when the cable goes up / down (the cable length counts the height fully; a way through trays that is longer than the cable falls back to the floor). |
| `ShortestTurnCost` | float | 0.250000 | The shortest way (playtest 2026-10-11: a cable was refused as too long although a short way existed - the tidy way went far around bundles, socket cells and crossings): when the cheapest way is longer than the cable,... |
| `SearchMarginRetryFactor` | float | 2.000000 | A search that ran into the edge of its box (Search Margin around both ends) without a way tries once more with a box this many times as big. |
| `ShelfStepCost` | float | 0.250000 | Cost of a shelf cell along a level (well below a floor cell: a long run on a shelf is the tidy way). |
| `WallShelfStepCost` | float | 0.500000 | The same along a wall cable shelf's level (0.9.5 A8: at 0.25 a cable ran a long way round on the wall shelf instead of straight on the floor; half a floor cell keeps the wall shelf the tidy way without long detours al... |
| `WallClimbNearSocketCells` | int | 2 | A climb up / down a wall shelf this many cells (or fewer) from the cable's own socket costs ShelfSocketClimbCost (0.9.5 A8). |
| `MaxWallBridgeCells` | int | 5 | 1.0.1 round 2 (Docs/Cables.md "Luftbrücken"): between two wall shelf pieces of one mount height on the same wall line, at most this many empty cells are crossed in the air at shelf height (UDCTCableLayoutSubsystem::Ge... |
| `WallBridgeStepCost` | float | 0.750000 | Cost of a cell crossed in the air between two wall shelves (a little above WallShelfStepCost, far below going down and up again). |
| `WallBridgeHeadroom` | float | 180.000000 | A gap at a mount height whose bottom is below this needs a wall behind every gap cell (no cable at chest height across a door or a walkway); higher mounts hang above heads and may cross openings. |
| `WallBridgeRefreshSeconds` | float | 2.000000 | The air gaps are looked at again at least this often (besides every build / move / sale) - a guest learns about things that arrive late. |
| `OverDeviceClearance` | float | 3.000000 | Straight up from a socket over its own low device onto the wall shelf above it (0.9.5 A8: a strip against the wall, outlets to the room): the cable passes over what stands there at least this far clear of it. |
| `PipeShelfCrossCost` | float | 1.000000 | Extra cost of a power / network cable or air duct crossing a pipe shelf over its top level (0.9.5 B2: up, over, down - never along it; a pipe shelf takes water and drain lines only). |
| `ShelfClimbCost` | float | 3.000000 | Cost of climbing onto a shelf level from the floor (and of coming down again): the shelf is only taken where it saves about two metres against a free floor lane - a lone piece beside a cable is never climbed. |
| `ShelfSocketClimbCost` | float | 0.500000 | The climb right at the cable's own socket (its free cell touches the shelf), and every climb of a way that favours the shelf. |
| `WallShelfHeightCost` | float | 0.250000 | A climb up / down a wall cable shelf costs this much more per cell of its height (the cable runs up the wall). |
| `PipeOnCableShelfCost` | float | 4.000000 | Extra cost of running along a cable shelf for a water / drain line where the hall has pipe shelves: a pipe shelf nearby wins. Paid on the first step along the level (0.9.5 B2: a hose hopping straight over a cable shel... |
| `ShelfOffLevelCost` | float | 2.000000 | Extra cost of each level away from a cable's home level (hoses bottom, power middle, network top): a full level sends it to the next. |
| `ShelfTakeUpCells` | int | 2 | After a shelf run is built, automatic cables with a floor stretch this many cells from it are laid again (onto it, if that is tidier). |
| `ShelfTakeUpMinCells` | int | 6 | Such a cable takes its new way only when that runs at least this many cells on the shelf (or climbs right at its own socket). |
| `PlanLogMilliseconds` | float | 5.000000 | Planning a cable that takes longer than this is logged (LogDCT: steps, time, result). |
| `bCablesThroughWalls` | bool | True | Cables may cross the line pieces of Walls & dividers. Off: every wall piece blocks like a machine (as before). |
| `WallPassCost` | float | 4.000000 | Extra cost (cells) of crossing a wall piece: the automatic way goes through a wall only where that saves a real detour. |
| `MaxWallPassThickness` | float | 17.000000 | A wall piece's collision box in the crossed cell may be at most this thick (across the piece) - a foot standing out of the line (office partition) or a thick post blocks its cell. |
| `WallPassPadding` | float | 1.200000 | Pass-through: room around the cables in the opening, width of its frame, how far the frame stands out of the wall's face. |
| `WallPassFrameWidth` | float | 1.600000 |  |
| `WallPassFrameDepth` | float | 0.700000 |  |
| `WallPassMaterial` | TSoftObjectPtr<UMaterialInterface> | (list / struct) | Material with a "Color" vector parameter for the pass-throughs (unset / missing: the engine basic shape material). |
| `WallPassFrameColor` | FLinearColor | (list / struct) | Frame colour per wall kind and the brush inside every opening. |
| `GlassPassFrameColor` | FLinearColor | (list / struct) |  |
| `FencePassFrameColor` | FLinearColor | (list / struct) |  |
| `RailingPassFrameColor` | FLinearColor | (list / struct) |  |
| `WallPassBrushColor` | FLinearColor | (list / struct) |  |
| `bCableMessRules` | bool | false | Cable mess rules: tripping over cables lying on each other (and kicking a rack's network cable loose), more network outages for network next to power, fewer for tidy racks, and their markers (while carrying a cable /... |
| `TidyFloorLength` | float | 300.000000 | A cable is tidy when it lies in no pile, runs alongside no cable of the other kind (power / network) and at most this far on the floor. |
| `TripChance` | float | 0.350000 | Sprinting over a pile: chance to trip (per pile cell entered). |
| `TripCooldown` | float | 8.000000 | A player trips at most this often. |
| `TripNoSprintSeconds` | float | 1.500000 | After tripping the player cannot sprint for this long. |
| `bTripKicksNetwork` | bool | True | Tripping over a pile with the network cable of a rack in it kicks that cable loose: the rack's network goes down (restart: hold E). |
| `InterferenceOutagePerCell` | float | 0.250000 | Network outages of a rack: + this share per cell its network cable runs alongside a power cable (interference). |
| `MaxInterferenceOutageFactor` | float | 4.000000 | Network outages of a rack: at most this factor from interference. |
| `TidyOutageFactor` | float | 0.500000 | Network outages of a rack whose cables are all tidy: x this factor. |
| `GridDotRadius` | float | 80.000000 | Grid dots around the aim (editor / carrying): radius of the dotted area, dot size (0 = off) and color. |
| `GridDotSize` | float | 4.000000 |  |
| `GridDotColor` | FLinearColor | (list / struct) |  |
| `bEditCablesInPlay` | bool | True | Laid cables can be edited in normal play with the cable tool (UDCTCableEditorComponent): C / R3 switches it on and off, aim + G selects a cable, G moves a corner / run, V adds a corner, X deletes one, Q straightens a... |
| `HandleGatherInterval` | float | 0.100000 | The cable tool looks for the cables at the aim (lighting / selection candidates) this often; not while something is being moved. |
| `DetourSearchMargin` | float | 400.000000 | Hand-laid cables (cable tool, UDCTCableRouteComponent::PlanManualRoute): two corners that are not lined up get an L; where neither L is free the way goes around what is in the way (a detour, shown amber) within this d... |
| `SocketKneeCells` | int | 1 | Moving a corner / a run right next to a socket (DCTCableEdit): the cable still leaves the socket straight for this many cells before its new bend (a knee), instead of turning right in front of the socket. |
| `SocketAimRadius` | float | 3.500000 | Cables are taken, plugged in and pulled out at the sockets only (never by aiming at the machine). A socket counts as aimed at when the view line passes it within an allowance that grows with the distance (Socket Aim A... |
| `SocketAimAngle` | float | 0.600000 | The allowance grows with the distance (a cone, not a cylinder): far sockets are as easy to hit as near ones. |
| `SocketAimMaxRadius` | float | 12.000000 | Upper limit of the allowance (sockets far from any other one). Never more than SocketAimSpacingShare of the distance to the nearest neighbour, so a near miss never lands on the next jack. |
| `SocketAimSpacingShare` | float | 0.480000 | A socket's allowance (and catch sphere) is at most this share of the distance to its nearest visible neighbour socket. |
| `SocketAimStickiness` | float | 0.900000 | The aimed socket stays until another one is clearly nearer the crosshair (its angle below this share of the aimed one's): no flicker between neighbours. 1 = off. |
| `SocketCatchRadius` | float | 3.000000 | Invisible catch sphere around every visible socket that only view traces hit (object type DCTSocketCatch): a view that just misses a small or low socket lands on its machine instead of the floor, so the prompt, E and... |
| `SocketCatchMaxRadius` | float | 8.000000 |  |
| `SocketAimDepth` | float | 12.000000 | How far a socket may lie behind the surface the view hits (sockets stick out of or sit in a recess of their machine). |
| `SocketMinFacing` | float | -0.150000 | Only the front of a socket counts (playtest 2026-10-11: the sockets at the back of a rack were reached - and unplugged - through its open front): the way from the socket's face to the eye, against the way the cable le... |
| `bSocketNeedsSight` | bool | True | The eye has to see the socket's front: a line to just in front of it may hit nothing (the catch spheres do not count). No socket through a rack's parts and back panel or over the box of a junction. |
| `SocketSightTolerance` | float | 4.000000 | The sight line may hit something this close to its end (the socket's own recess, the plug of its cable). |
| `ProtectedUnplugHoldSeconds` | float | 0.600000 | Pulling out the cable of a distributor / junction that feeds racks is a hold of this long - the prompt says how many racks it cuts off ("Unplug the network cable (hold) - cuts off 7 racks"). Playtest 2026-10-11: one q... |
| `SocketOutlineStencil` | int | 1 | Outline of the aimed socket: stencil value of the interaction outline (1 = the usual outline color, 0 = no outline). |
| `KindLooks` | TArray | (list / struct) | Per-kind line looks (tube radius / material / colours, plug and socket meshes), at most one entry per kind; a kind without an entry keeps its built-in look. Read through FindKindLook (route component, port component,... |
| `HandleMesh` | TSoftObjectPtr<UStaticMesh> | (list / struct) | Handle mesh (centered, ~100 cm across like the engine sphere); unset = engine sphere. |
| `HandleMaterial` | TSoftObjectPtr<UMaterialInterface> | (list / struct) | Handle material with a "Color" vector parameter (unlit / emissive looks best); unset = engine basic shape material. |
| `HandleSize` | float | 14.000000 | Diameter of a cable point handle. |
| `InsertHandleSize` | float | 8.000000 | Diameter of an "insert a point here" handle (middle of every piece). |
| `HandleHeight` | float | 6.000000 | Handles hover this high above the floor. |
| `PointColor` | FLinearColor | (list / struct) | Point the player placed. |
| `AutoPointColor` | FLinearColor | (list / struct) | Bend of an automatic route (moving it turns the cable into a laid one). |
| `InsertColor` | FLinearColor | (list / struct) |  |
| `HoverColor` | FLinearColor | (list / struct) | Hovered handle. |
| `DragColor` | FLinearColor | (list / struct) | Point being moved / not allowed there. |
| `InvalidColor` | FLinearColor | (list / struct) |  |
| `HandleBrightness` | float | 1.200000 | Brightness factor for the colors (emissive materials). |
| `ShelfLevelColors` | TArray | (list / struct) | Colour of each cable shelf level, bottom to top: the stripe of the modelled side bars (models_shelf.py - the bar itself has the colour of the line: silver air, black power, green network). Only the small end ticks of... |
| `PipeShelfLevelColors` | TArray | (list / struct) | The same of the pipe shelf: drain at the bottom, water in the middle, both on top. |
| `ShelfHandleSize` | float | 9.000000 | Diameter of a handle on a cable shelf (no lift: a bigger, lifted sphere would reach into the rungs of the level above). |
| `ShelfStalkHeight` | float | 55.000000 | A handle on a cable shelf gets a thin stalk up to this height above the floor with a small head (readable from the aisle and from above). |
| `ShelfLaneGlowCells` | int | 6 | While dragging onto a shelf: the lane the cable will lie in glows this many cells around the target. |
| `ShelfLaneGlowColor` | FLinearColor | (list / struct) | The lane glow pulses between this colour and DragColor. |
| `ShelfLaneGlowPulseHz` | float | 2.000000 |  |
| `PileColor` | FLinearColor | (list / struct) | Markers on piles (trip hazards) and on cells with interference while carrying a cable / moving a cable point (Cable mess rules). |
| `InterferenceColor` | FLinearColor | (list / struct) |  |
| `MessMarkerSize` | float | 9.000000 |  |
| `BundleGap` | float | 0.400000 | Gap between cables lying side by side (and between a cable and the one it goes over). |
| `TransitionLength` | float | 20.000000 | Out of a socket the cable glides across onto its place in the lane over at most this length (no jog on the spot). |
| `StackDropLane` | float | 6.000000 | Junction stacks (Docs/Cables.md, "Junctions stapeln"): the cables of a stack's levels come down beside the sockets' axis (side by side, in the order their cables go: ADCTDistributor::UpdateStackLanes) - stacked socket... |
| `StackLaneGap` | float | 0.500000 | Junction stacks: the least air between the drops of two levels (tube to tube), as between the cables of a bundle on the floor. |
| `StackLaneSwing` | float | 4.000000 | A stacked level's cable swings over to its lane within this length after the plug, then runs straight out to its drop (1.0.2: short, so the swing of a lower level is done before the drops of the levels above it come d... |
| `RampSlope` | float | 0.350000 | Where a cable goes over others: how steep it goes up / down (height per length). |
| `ShapeSampleStep` | float | 2.000000 | Cables are checked against each other every this far along (crossings). |
| `RedrawBudgetMs` | float | 3.000000 | How long per frame laid cables are drawn again after the bundles changed (a cable that leaves a bundle shifts its neighbours: dozens of tubes are built anew). What does not fit follows in the next frames - the cable t... |
| `CableWorkBudgetMs` | float | 4.000000 | How long per frame the server lays other cables again one after the other (cables near a new cable shelf taken up, cables under something built; UDCTInfrastructureComponent::QueueCableWork) - at least one a frame, the... |
| `SelfCrossingMinSeparation` | float | 30.000000 | A cable crossing itself (two of its pieces more than this far apart along it touch, e.g. a hand-laid loop): one piece goes over the other like over another cable. Closer pieces are its own bends. |
| `ClipEveryCells` | int | 6 | Floor clips: one per bundle every this many cells along a straight lane (where all its cables run straight on the floor). |
| `ClipMargin` | float | 0.800000 | A clip reaches this far past the outer cables of its bundle and this much higher than the thickest one. |
| `ClipClearance` | float | 1.000000 |  |
| `MaxSplitterStages` | int | 5 | Junctions a line takes in a row (also water / drain junctions - counted from the source; ADCTDistributor::CountsInChain). Strips, MV switchgear, manifolds and collectors (1.0.2, user test), a combiner, transformer, UP... |
| `SplitterSizes` | TArray | (list / struct) | What a junction or a power / coolant / network strip carries per size (size 1 first; kW, a network splitter: racks). Over it the racks behind it run slower on the overload curve (UDCTHardwareCatalog::ThrottleSlope). T... |
| `SplitterUpgradeCosts` | TArray | (list / struct) | Price of the upgrade to size 2, 3, ... (in place with U; selling pays back everything paid). |
| `SplitterSizeLevels` | TArray | (list / struct) | Company level each size unlocks at (size 1 first). 1.0: the 200 kW size comes with the Logistics Hall at level 6 (was 5). 0.9.9 (user 2026-11-29: "eine 4. Update-Stufe mit 400 kW Limit für 50k"): 400 at level 9 with t... |
| `DamageProofSplitterClass` | int | 4 | fixes6 (user 2026-11-29: "T4-Kabel ... aus Level-4-Splittern rein und raus sollten nicht mehr kaputt gehen"): the cables at a splitter of this size or bigger (the 400 kW size; an older save's legacy trunk too) take no... |
| `SplitterWarnShare` | float | 0.850000 | From this share of its size a splitter warns (LED frame yellow, value in the warning colour). |
| `DialFaceDistance` | float | 900.000000 | Within this distance the stage display on a junction's lid turns to face the local player (out of it, it stays as it is). |

### DCTCloudSettings

Cloud renting (1.0 wave 3, Docs/Impl_1.0/01_Design.md sections 6 and 7b; Project Settings -> Game -> DCT Cloud). Pay is set relative to what the racks earn on projects (UDCTComputeSettings::GetReferenceValuePerTokPerMin): stable + completion bonus + reputation. Offer rate, contract sizes and pay are fitted with sim v4 in wave 3 (Scripts/econ/rules_v4.py x['cloud'], Docs/Impl_1.0/log_sim3.md 4.2...

| Field | Type | Default | What it does |
|---|---|---|---|
| `OfferEveryMinMinutes` | float | 3.000000 | A new offer every this many company minutes (random in between; x the market's CloudOfferRate, faster with reputation). Wave 3 balance (log_sim3.md 4.2): 3-7 min, not the plan's 1-3 - the ops manager takes almost ever... |
| `OfferEveryMaxMinutes` | float | 7.000000 |  |
| `FirstOfferSeconds` | float | 20.000000 | The first offer after the cloud unlocked (or a load without offers) comes this soon. |
| `OfferExpiryMinMinutes` | float | 2.000000 | An offer stays on the board this long (random in between). |
| `OfferExpiryMaxMinutes` | float | 5.000000 |  |
| `CompetitorTakePerMinute` | float | 0.100000 | Chance per minute that a competitor takes an open offer first. |
| `BaseMaxOffers` | int | 3 | Open offers at most: BaseMaxOffers + MaxOffersPerStar x (stars - 1), rounded down. |
| `MaxOffersPerStar` | float | 0.500000 |  |
| `OfferRatePerStar` | float | 0 | Offers come this much faster per star above 1 (0.1: 5 stars x 1.4). Wave 3 balance: 0 - reputation already brings bigger contracts and better pay; +40 % offers at 5 stars gave the cloud ~+30 % income share in the sim... |
| `MaxContracts` | int | 6 | Contracts running at once at most. |
| `MinCompanyRacks` | int | 2 | No offers while the company has fewer complete compute racks. |
| `MaxRackShare` | float | 0.300000 | An offer asks for at most this share of the company's compute racks (at least one). |
| `bPickCheapestRacks` | bool | True | Which racks a contract takes (Auto and group picks; the ops manager's own list on a tie): after the Cloud standby racks the free ones before racks on a project, and for an "N racks >= tier" contract the slowest that m... |
| `AskQuantileMin` | float | 0.200000 | The speed an "N racks" offer asks of every rack (FDCTCloudOffer::MinTokensPerSecond, sim v4 min_tps, rules_v4.py _new_offer): the spec tok/s of the rack at a random quantile AskQuantileMin..AskQuantileMax of the compa... |
| `AskQuantileMax` | float | 0.900000 |  |
| `AskTpsShare` | float | 0.950000 |  |
| `RepSizePerStar` | float | 0.250000 | Bigger customers with reputation: racks asked x (1 + this x (stars - 1)). |
| `TokensPerSecondStep` | float | 50.000000 | Tok/s demands are rounded to this. |
| `FallbackTokensPerTier` | TArray | (list / struct) | Typical tok/s of a rack per tier (index 0 = T1) when the company has none of that tier (the ask and pay of an offer it cannot take anyway). |
| `PayMin` | float | 0.720000 | Pay per minute = the projects value of its tok/s x random(PayMin, PayMax) x kind x SLA x reputation x the market's CloudPay. Wave 3 balance (log_sim3.md 4.2): 0.72-0.89 = sim pay_scale 0.85 x the kinds' range / the av... |
| `PayMax` | float | 0.890000 |  |
| `SlaLevels` | TArray | (list / struct) | The SLAs and what each pays more (same index). |
| `SlaPayFactors` | TArray | (list / struct) |  |
| `RepPayPerStar` | float | 0.030000 | Pay + this per star above 1 (wave 3 balance: +3 %, 5 stars +12 %). |
| `CompletionBonusShare` | float | 0.150000 | Bonus for a fulfilled contract: this share of its nominal pay. |
| `PenaltySharePerPoint` | float | 0.020000 | Below the SLA: this share of the nominal pay per percentage point missed (2 % per point). |
| `CancelFeeShare` | float | 0.250000 | Cancelling: this share of the pay that was still to come - on top of the SLA penalty of the part measured so far (pro rata) and the pause fees owed, so a cancel is never cheaper than finishing below the SLA. |
| `PausePenaltyShare` | float | 0.150000 | A paused render farm costs this share of its pay per minute while paused, for at most MaxPauseSeconds per contract. |
| `MaxPauseSeconds` | float | 180.000000 |  |
| `StorageStep` | int | 250000 | Storage capacity needs are rounded up to this and are at least StorageMin. |
| `StorageMin` | int | 500000 |  |
| `SpareMinReputation` | float | 3.000000 | Hot spares: from this reputation on, a running rack of group SpareGroup steps in for a rented rack down for SpareDelaySeconds. |
| `SpareGroup` | int | 6 | The rack group of the hot spares (1..6 = A..F). |
| `SpareDelaySeconds` | float | 5.000000 |  |
| `SlaWarnAfterSeconds` | float | 30.000000 | "SLA at risk" once the measured SLA is below the target after this long. |
| `TerminateMarginPoints` | float | 15.000000 | The customer ends the contract when the measured SLA is this many points below the target, after TerminateAfterShare of the run (0 = never). |
| `TerminateAfterShare` | float | 0.250000 |  |
| `LoadGraceSeconds` | float | 10.000000 | After a load the running contracts wait this long (company time) while generators and racks start up again (no SLA, no pay, no checkpoints). |
| `StartReputation` | float | 1.000000 |  |
| `RepGain` | float | 0.250000 | Stars per fulfilled / breached contract (x the kind's RepFactor). |
| `RepLoss` | float | 0.500000 |  |
| `FiveNinesBonus` | float | 0.100000 | Extra stars for a fulfilled 99.5 % contract. |
| `CancelRepLoss` | float | 0.600000 | Stars lost when a player cancels / the customer terminates. |
| `TerminateRepLoss` | float | 0.750000 |  |
| `EnterpriseTeaserWeight` | float | 0.250000 | Enterprise offers while no rack is capable (wave 4 mainframes): their weight x this (a rare teaser). |
| `Kinds` | TArray | (list / struct) | Index = EDCTCloudKind. |
| `Customers` | TArray | (list / struct) |  |
| `StepSeconds` | float | 0.500000 | The board and the contracts step this often (company time). |
| `BookSeconds` | float | 10.000000 | Pay goes into the account this often (one ledger booking). |

### DCTComputeSettings

Rack modes and the Compute board (1.0, Docs/Impl_1.0/01_Design.md section 6 + 7b; Project Settings -> Game -> DCT Compute). The reference value is what one tok/s of rack output earns per minute on projects at a company level: the Compute board shows it as the Projects $ per rack-minute, and the mining (UDCTMiningComponent) and cloud (UDCTCloudComponent) pay derive from it ("platforms must matte...

| Field | Type | Default | What it does |
|---|---|---|---|
| `ReferenceValuePerTokPerMin` | TArray | (list / struct) | $ that one tok/s of rack output earns per minute on projects at company level 1..12 (index 0 = L1); mining and cloud pay derive from it. The expected value of project work (products pay it over their life) as measured... |
| `MiningWarmupSeconds` | float | 20.000000 | A rack that switches to Mining mines nothing for this long (economy clock: frozen while the company's time is stopped). "WARMING UP". |
| `HintRatio` | float | 1.300000 | DataAI's Compute hint: another mode pays at least this many times the Projects $ per rack-minute ("Mining pays 1.4x your projects"). |
| `HintHoldSeconds` | float | 20.000000 | The hint's condition must hold this long (prices move: no hint for a spike). |
| `HintCooldownSeconds` | float | 600.000000 | At most one Compute hint per machine this often (on top of the line's own DataAI cooldown). |
| `HintCheckSeconds` | float | 5.000000 | The hint looks at the numbers this often (real seconds). |
| `BoardUpdateSeconds` | float | 0.500000 | The board recomputes its numbers (racks, $ per rack-minute) at most this often while it is open (real seconds). |

### DCTDecorSettings

Project Settings -> Game -> DCT Decor: the decoration you can use (user 2026-10-10: "die Deco Items cooler machen ... dass man sich an der Kaffeemaschine Kaffee holen kann ... und solche Sachen"): the drinks of the coffee corner / water cooler / vending machine, how they sit in the hand, the floor lamp, the swinging strips of the strip curtain. The whiteboard and the arcade machine have their o...

| Field | Type | Default | What it does |
|---|---|---|---|
| `Coffee` | FDCTConsumableSpec | (list / struct) |  |
| `Water` | FDCTConsumableSpec | (list / struct) |  |
| `Soda` | FDCTConsumableSpec | (list / struct) |  |
| `HandBone` | name | hand_r | Bones of the player model the drink is held by (others see it there): the drink's GripPoint (the mug's handle) sits on the arm's end - HandGripAlong past HandBone along the forearm (ForearmBone -> HandBone). The cup t... |
| `ForearmBone` | name | lowerarm_r |  |
| `HandGripAlong` | float | 1.500000 |  |
| `HeldScale` | float | 2.000000 | Size of the drink in the others' view (1 = real size; the bean's hands are big, a real mug looked tiny - user 2026-10-11). |
| `HandOffset` | FVector | (list / struct) | Extra shift of the cup, in its own frame (cm at real size x HeldScale: X / Y across, Z up its axis). |
| `HandRotation` | FRotator | (list / struct) | Extra rotation of the cup about its grip point, on top of the animated hand (0: as animated - the handle faces the hand). |
| `ThirdPersonSipDelay` | float | 2.000000 | What the others see: a sip ThirdPersonSipDelay seconds after taking the drink, then every ThirdPersonSipInterval seconds. A sip lasts ThirdPersonSipSeconds (the DrinkSip animation's length; the animation brings the cu... |
| `ThirdPersonSipInterval` | float | 6.000000 |  |
| `ThirdPersonSipSeconds` | float | 1.400000 |  |
| `FirstPersonOffset` | FVector | (list / struct) | Own first person view: the drink relative to the camera (X forward, Y right, Z up). |
| `FirstPersonRotation` | FRotator | (list / struct) |  |
| `SipSeconds` | float | 0.800000 | Sip: the cup comes up towards the face for this long every SipInterval seconds. |
| `SipInterval` | float | 1.600000 |  |
| `SeatCapsuleHeight` | float | 50.000000 | Sitting (chair, sofa): the player's capsule center this high above the cushion top (the seat place, ADCTSeat::Seats). The bean's hip joint is 42 cm above its feet and the capsule center 80; the Sit animation lays the... |
| `StandUpDistance` | float | 60.000000 | Standing up: at least this far from the place (in front, else to the side or behind) - farther where the seat reaches farther, the capsule always clears it (ADCTCharacter::FindStandUpLocation). |
| `LampBrightness` | float | 4.000000 | Floor lamp: brightness, reach and color of its light (no shadows: cheap). A soft fill light without inverse-square falloff (playtest 2026-11-21: "nicht heller als der Rest"): LampBrightness ~ lux added right at the la... |
| `LampRadius` | float | 450.000000 |  |
| `LampFalloffExponent` | float | 2.000000 | How fast the lamp's light fades towards LampRadius (2 = soft and wide, 8 = mostly near the lamp). |
| `LampColor` | FLinearColor | (list / struct) |  |
| `LampShadeGlow` | float | 0.600000 | Glow of the lamp shade while the lamp is on (M_DCT_LowPoly EmissiveStrength of the mesh's "Shade" material slot; the bulb glows at 1, off = 0). Playtest 2026-11-21: "Material des Floorlamp-Schirms muss sich aendern we... |
| `LampMaxDrawDistance` | float | 3000.000000 | The light stops rendering this far from the camera (0 = always). |
| `bCurtainSwing` | bool | True | Strip curtain (ADCTStripCurtain): the PVC strips swing when someone walks through (playtest 2026-10-11). Cosmetic: every machine moves its own strips from the characters it sees, nothing replicates; off = the strips j... |
| `CurtainWakeDistance` | float | 120.000000 | A character this close to the curtain (beside the capsule) wakes it up; it sleeps again once nobody is near and the strips hang still. |
| `CurtainCheckInterval` | float | 0.150000 | How often a sleeping curtain looks for characters near it. |
| `CurtainStiffness` | float | 14.000000 | Pull back to hanging straight (gravity, 1/s^2): higher = the strips swing back faster. |
| `CurtainDamping` | float | 2.400000 | Damping of the swing (1/s): higher = the strips settle sooner. |
| `CurtainBendStiffness` | float | 45.000000 | Each strip is an upper and a lower piece: how hard the lower piece follows the upper one (1/s^2). Lower = floppier strips that bend more around a body and lag behind a swing. |
| `CurtainMaxSwing` | float | 75.000000 | The strips swing at most this far forward / back. |
| `CurtainMaxSideSwing` | float | 15.000000 | The upper pieces swing at most this far sideways (a strip hangs on its whole width: beyond this a gap shows under the header). The lower pieces part further by bending (CurtainMaxBend). |
| `CurtainMaxBend` | float | 50.000000 | The lower piece of a strip bends at most this far against the upper piece. |
| `CurtainBodyMargin` | float | 3.000000 | Bodies push the strips as their collision capsule plus this margin (the strips are not infinitely thin). |
| `CurtainPushCarry` | float | 0.600000 | Share of the push speed a strip keeps when the body lets go of it (0 = it falls straight back, 1 = it swings on at full speed). |
| `CurtainMaxSwingSpeed` | float | 360.000000 | Swing speed limit (degrees per second): a fast body does not fling the strips around. |

### DCTLoanSettings

The bank (Project Settings -> Game -> DCT Loans; Docs/Economy.md, "Kredite"). A loan bridges the wait for the next location or more racks and costs a fee that buys time: taking one must make sense, but saving up stays cheaper.

| Field | Type | Default | What it does |
|---|---|---|---|
| `CreditLines` | TArray | (list / struct) | The most a company of a level can borrow (index 0 = level 1). Level 3 covers the Old Warehouse; from level 9 on ~10 minutes of income. |
| `Plans` | TArray | (list / struct) | The terms to choose from. |
| `AmountShares` | TArray | (list / struct) | The amounts to choose from, as shares of the credit line. |
| `MaxRevenueShare` | float | 0.500000 | Payments take at most this share of the company's revenue (playtest 2026-11-07: $3,300/min at $2,000/min revenue kept the account in the red for about 14 minutes - nothing to buy, nothing to do). The term stretches, s... |
| `LateInterestPerMinute` | float | 0.008000 | After the term what is left grows by this share per minute, up to the fee of the longest plan (else the shortest term is always the best). |
| `EarlyRepayRebate` | float | 0.500000 | Repaying early: this share of the fee not yet earned by the bank is forgiven. |

### DCTMainframeSettings

1.0 mainframe T6 (ADCTMainframe, Docs/Impl_1.0/01_Design.md 5.5): its built-in supply, the chassis draw and the blade failure incident. Project Settings -> Game -> DCT Mainframe; every default is a member default (no ini section). The wave 6 balancing pass re-fits them with the sim. The blades' own numbers (faulty share, role factors) are UDCTBladeSettings.

| Field | Type | Default | What it does |
|---|---|---|---|
| `SupplyWatts` | float | 60000.000000 | The mainframe's built-in power supply (blades have none of their own): carries this much load. Eight Blade L with B300 GPUs draw about 53 kW, so it never holds a real fleet back (design: "30-40 kW full; needs a big li... |
| `SupplyEfficiency` | float | 0.970000 | Efficiency of the built-in supply (the line delivers the blades' load / this). |
| `ChassisWatts` | float | 1200.000000 | The chassis' own draw while at least one blade is in (backplane, pumps, fans; also heat). |
| `bBladeFailures` | bool | True | Blade failures happen at all (the incident director paces them like every other incident). |
| `BladeMeanMinutes` | float | 320.000000 | Mean minutes of running between two failures of ONE blade (a full mainframe of 8: about every 40 minutes, before the director's pacing). |
| `MinSecondsBetweenBladeFailures` | float | 240.000000 | Never two blade failures closer than this (company-wide, economy clock). |
| `BladeGraceSeconds` | float | 240.000000 | No blade of a mainframe fails within this long after it was built / loaded / a blade failed or was swapped (economy clock). |
| `RackWeight` | int | 2 | 0.9.5 (B1, user decision 2026-11-27): a mainframe counts as this many racks for projects (ADCTServerRack::GetRackWeight: rack caps of sizes and trainings, the project managers' idle racks, the console's rack counts) -... |

### DCTMarketSettings

Market events (1.0, Docs/Impl_1.0/01_Design.md section 6; Project Settings -> Game -> DCT Market): one every MinIntervalMinutes .. MaxIntervalMinutes company minutes from MinLevel on, only events whose effects the company can feel (coin events after mining was founded, cloud events once the cloud board is unlocked, platform events with a founded AI platform). Numbers are first values for the wa...

| Field | Type | Default | What it does |
|---|---|---|---|
| `bEnabled` | bool | True |  |
| `MinLevel` | int | 4 | No events below this company level (mining, the first platform events). |
| `CloudLevel` | int | 7 | Cloud effects (pay, offer rates) count once the cloud board is unlocked (UDCTCloudComponent::IsUnlocked); this level only without a cloud component. |
| `MinIntervalMinutes` | float | 6.000000 | Company minutes between two events (rolled anew after every event; the clock stands still while time is stopped). |
| `MaxIntervalMinutes` | float | 10.000000 |  |
| `MaxActiveEvents` | int | 3 | At most this many events at once (a planned one waits for the next interval). |
| `MaxRecentEvents` | int | 3 | Ended events the ticker keeps (the last few, at most RecentMinutes old). Replicated: keep it small. |
| `RecentMinutes` | float | 10.000000 |  |
| `MinEffect` | float | 0.200000 | Several events multiply; the product of one effect stays within these. |
| `MaxEffect` | float | 5.000000 |  |
| `AnnounceWindowSeconds` | float | 15.000000 | The toast announces an event (or its next phase) only this soon after it began (joining players and loaded saves stay quiet). |
| `Events` | TArray | (list / struct) | The kinds of events (order = nothing; Weight decides). |

### DCTMiningSettings

Crypto mining (1.0, Docs/Impl_1.0/01_Design.md sections 6 + 7b; UDCTMiningComponent; Project Settings -> Game -> DCT Mining). Fitted with sim v4 in wave 3 (Scripts/econ/rules_v4.py x['mining'], Docs/Impl_1.0/log_sim3.md 4.3, log_balance3.md): a rack mining a coin at its start price earns about (its MH/s x TokensPerMegahash) x UDCTComputeSettings::GetReferenceValuePerTokPerMin(level) - what a ra...

| Field | Type | Default | What it does |
|---|---|---|---|
| `bEnabled` | bool | True |  |
| `FoundCost` | int | 10000 | What founding the mining operation costs (Agent Ops -> Compute -> Mining; finance category Mining). Its level: UDCTHardwareCatalog::MiningModeLevel. Wave 6 balance (Docs/Impl_1.0/log_balance.md): $15k -> $10k - mining... |
| `Coins` | TArray | (list / struct) | The coins (index 0 = the default coin of every rack). Append only. |
| `TokensPerMegahash` | float | 0.580000 | Tok/s that one MH/s of hash is worth at a coin's start price (ValueFactor 1, difficulty 1): a rack's pay per minute = its MH/s x this x the reference value of the level x the coin's value now. 0.58 (sim v4 tok_per_has... |
| `DifficultyGrowth` | float | 0.020000 | Difficulty of every coin: x (1 + DifficultyGrowth) every DifficultyStepSeconds of the mining clock (design: +2 % per 5 min). |
| `DifficultyStepSeconds` | float | 300.000000 |  |
| `NetworkFloorRacks` | float | 0 | The networks also count this many average compute racks of the company (wave 3 balance: 0 - MinNetworkMegahash covers a small company). |
| `MinNetworkMegahash` | float | 100.000000 | Every coin's network (before its NetworkShare) is never below this (MH/s; sim v4: the L1-L4 network of 1,000 H/s = 100 MH/s, about the engaged company's L4 hash x NetworkScaleByLevel). |
| `NetworkScaleByLevel` | TArray | (list / struct) | The other miners' hash per company level 1..12 (index 0 = L1; a missing level repeats the last) as a multiple of the company's compute hash (every compute rack at full speed + NetworkFloorRacks average racks): a coin'... |
| `NetworkUpdateSeconds` | float | 2.000000 | The networks follow the company's compute this often (also before founding: the Compute board's estimate). |
| `PriceStepSeconds` | float | 5.000000 | One step of the price walk (mining clock). |
| `RegimeSwitchPerMinute` | float | 0.040000 | Chance per minute that a coin's market regime changes (calm / bull / bear, picked at random). |
| `MaxWalk` | float | 2.500000 | The walk never leaves +/- this much log price around the start price (x12 / /12). |
| `HistoryStepSeconds` | float | 30.000000 | The price chart on the coin cards: one sample this often, this many samples (48 x 30 s = one market day of 24 minutes: the cards' "· 24 min" change). |
| `HistorySamples` | int | 48 |  |
| `MarketDayMinutes` | float | 24.000000 | Length of a "market day" (company minutes): the daily volume, the coin cards' change, and how long the market remembers sales (the sold coins fade with this time constant) and the company's hash in the volume (smoothe... |
| `ReferenceMegahashPerKW` | float | 240.000000 | Pays per watt (GreenHash): a rack with this many MH/s per kW of its input power gets x1 (a B300 rack x1.11, an H100 rack x0.73). |
| `WattFactorMin` | float | 0.400000 |  |
| `WattFactorMax` | float | 1.500000 |  |
| `SlippageFreeShare` | float | 0.050000 | Sales up to this share of the coin's daily volume cost nothing; above it the price slips (plan: ~5 %). Counted over the coins sold recently (FDCTMiningCoin::SoldRecently, fading over a market day) plus this sale, so t... |
| `SlippageSlope` | float | 1.000000 | The price slips by this share for every share of the daily volume above the free part (the sale gets the average of its stretch). |
| `MaxSlippage` | float | 0.600000 |  |
| `PriceImpactShare` | float | 0.500000 | After a sale the market price keeps this share of the slip (big sales push the price down; the walk brings it back). |
| `bSalesGiveXP` | bool | True | Coin sales count for XP like product revenue (sim v4: xp_from_mining). |
| `CoinSwitchSeconds` | float | 10.000000 | A mining rack that changes its coin joins the new pool for this long (mines nothing meanwhile; 0 = at once). |
| `MaxRackEntries` | int | 512 | At most this many racks with a coin of their own (the replicated list; the default coin needs no entry). |
| `RateSmoothingSeconds` | float | 4.000000 | The coin cards' rates ($ per minute, coins per minute) are smoothed over about this long. |
| `LogIntervalSeconds` | float | 60.000000 | "Economy mining:" log line this often (mining clock; 0 = never). |

### DCTOutfitSettings

The wardrobe (Docs/Wardrobe.md; Project Settings -> Game -> DCT Wardrobe): the range of items, the palette for tintable ones, what the employees wear and the portrait studio that renders the previews. Defaults are the C++ constructor's; the models come from ArtSource/Scripts/models_outfits.py (items, skinned by outfit_rig.py, with a variant per top for Neck / Back) and models_tops.py.

| Field | Type | Default | What it does |
|---|---|---|---|
| `Items` | TArray | (list / struct) |  |
| `Palette` | TArray | (list / struct) |  |
| `EmployeeItemChance` | float | 0.300000 | Employees (Docs/Staff.md): the chance per free slot to wear something (not the slot of their role's accessory). |
| `EmployeeTopChance` | float | 0.500000 | ... and for a top (hoodies and shirts make the office colorful). |
| `EmployeeMaxPrice` | int | 2000 | Employees wear nothing more expensive than this (and nothing bPlayersOnly). |
| `Lanyard` | TSoftObjectPtr<USkeletalMesh> | (list / struct) | The employees' lanyard + badge: on the bare body / over a top (skinned, SK_DCT_Lanyard / SK_DCT_LanyardTop). |
| `LanyardTop` | TSoftObjectPtr<USkeletalMesh> | (list / struct) |  |
| `PlayerBody` | TSoftObjectPtr<USkeletalMesh> | (list / struct) | Portrait studio (previews in the wardrobe, staff portraits, item icons): the bodies and the idle they stand in. |
| `EmployeeBody` | TSoftObjectPtr<USkeletalMesh> | (list / struct) |  |
| `IdleAnimation` | TSoftObjectPtr<UAnimSequence> | (list / struct) |  |
| `StudioLocation` | FVector | (list / struct) | Where the studio stands (far under the level, out of every view). |
| `PortraitBackdrop` | FLinearColor | (list / struct) | Backdrop of portraits / icons and of the wardrobe preview (linear). |
| `PreviewBackdrop` | FLinearColor | (list / struct) |  |
| `ExposureBias` | float | 0 | Exposure of the studio captures (EV bias with manual exposure). |
| `KeyLight` | float | 60.000000 | Studio lights (candela). |
| `FillLight` | float | 22.000000 |  |
| `RimLight` | float | 45.000000 |  |
| `BackdropGlow` | float | 12.000000 | The glow on the backdrop behind the bean (candela). |
| `PortraitSize` | int | 320 | Pixel size of a portrait / an item icon and of the wardrobe preview - about twice the size they are shown at (they are shrunk with mips: smooth edges). |
| `PreviewSize` | FIntPoint | (list / struct) |  |

### DCTOverdriveSettings

Overdrive keyboards (Project Settings -> Game -> DCT Overdrive) - every number of the system in one place. Under the big ops screen four keyboards (ADCTKeyboardStation, one player each) start the minigame "Prompt Sprint": key prompts run along a lane and have to be hit when they cross the ring. Economy v2 (spec §10): a finished round with a rating of at least MinScoreToCharge charges the compan...

| Field | Type | Default | What it does |
|---|---|---|---|
| `SpeedBonus` | float | 0.400000 | Work bonus of a burst (0.4 = +40 % work, work rate x1.4) - for products, updates and trainings, not for the token income. |
| `StrengthPerExtraPlayer` | float | 0.100000 | +this per extra player who charged the meter (co-op) ... |
| `MaxStrength` | float | 0.700000 | ... up to this bonus. |
| `BurstSeconds` | float | 120.000000 | Length of a burst (counted only while a rack works on a project). |
| `CooldownSeconds` | float | 120.000000 | Company-wide pause after a burst: rounds can be played for score but add no charge. |
| `LoadMultiplier` | float | 1.100000 | Racks draw this much power and make this much heat while a burst runs (tight supplies throttle). |
| `bPauseWithoutWork` | bool | True | The burst only runs down while at least one rack works on a project (it is never wasted on an idle company). |
| `GigRevenueSeconds` | float | 10.000000 | A round that would charge the meter also pays cash at any time: rating x this many seconds of the company's revenue, at least GigMinimum x rating (playtest 2026-11-07: "nur auf Geld warten, nix selbst dagegen machen")... |
| `GigMinimum` | int | 60 |  |
| `ChargePerRound` | float | 0.350000 | Charge of a perfect round (rating 1): 0.35 = three perfect rounds fill the meter. |
| `ChargeExponent` | float | 1.250000 | Charge = ChargePerRound x rating ^ this (> 1: good play matters more). |
| `MinScoreToCharge` | float | 0.300000 | A round rated below this adds no charge. |
| `MinHitsForReward` | int | 1 | A round with fewer hits adds nothing (no overdrive for standing at the keyboard). |
| `JoinWindowSeconds` | float | 8.000000 | When a player starts a round, the other free keyboards offer to join the same chart this long. |
| `AccuracyWeight` | float | 0.750000 | Rating = AccuracyWeight x accuracy + StreakWeight x (best streak / prompts), divided by the sum of both weights. |
| `StreakWeight` | float | 0.250000 |  |
| `GoodCredit` | float | 0.600000 | A "good" hit counts this much of a perfect one in the accuracy. |
| `StrayPenalty` | float | 0.500000 | A press without a prompt at the ring counts this much of a missed prompt in the accuracy (stops mashing all keys). |
| `CountdownSeconds` | float | 3.000000 | "3 - 2 - 1" before the first prompt. |
| `RoundSeconds` | float | 24.000000 | Length of a round after "GO". |
| `LeadInSeconds` | float | 1.200000 | First prompt at the ring this long after "GO". |
| `LeadOutSeconds` | float | 0.800000 | No prompt in the last seconds of the round. |
| `StartInterval` | float | 0.800000 | Time between two prompts at the start and at the end of the round (the tempo rises in between). |
| `EndInterval` | float | 0.360000 |  |
| `TempoCurve` | float | 1.200000 | How the tempo rises: 1 = evenly, > 1 = calm start and a fast finish. |
| `DoubleNoteChance` | float | 0.120000 | Chance of a quick double (half a step) while the tempo leaves at least MinNoteGap for it. |
| `MinNoteGap` | float | 0.280000 | Prompts are never closer than this. |
| `MaxSameLaneInRow` | int | 2 | At most this many prompts of the same direction in a row. |
| `ApproachSeconds` | float | 1.600000 | How long a prompt takes from the end of the lane to the ring (shorter = faster scrolling). |
| `PerfectWindow` | float | 0.080000 | Hit within +- this of the prompt crossing the ring = perfect. |
| `GoodWindow` | float | 0.160000 | Hit within +- this = good; later the prompt counts as missed. |
| `EarlyResultTolerance` | float | 1.500000 | A result may arrive this much before the round could be over (clock differences); earlier results are refused. |
| `MaxResultDelay` | float | 12.000000 | No result this long after the round should have ended: the round counts as abandoned and the keyboard is free again. |
| `ResultHoldSeconds` | float | 25.000000 | After the result the player keeps the keyboard this long at most (result screen), then it is free again. |
| `MaxPlayerDistance` | float | 400.000000 | A player farther away from the keyboard loses it (pushed away, teleported). |
| `TickInterval` | float | 0.250000 | Server step of the countdown. |
| `ResyncInterval` | float | 5.000000 | The replicated countdown is corrected at least this often (clients count down on their own in between). |
| `IdleKeyboardColor` | FLinearColor | (list / struct) | Free keyboard: tint of the white keys / underglow of SM_DCT_OpsKeyboard (a taken one shows the player's color). |
| `KeyboardColorParameter` | name | Color | Vector parameter of the keyboard material that takes the tint (M_DCT_LowPoly: "Color"). |
| `bStationCamera` | bool | True | While playing, the camera moves in front of the ops screen (off: the first-person view stays, movement is locked either way). |
| `CameraBlendTime` | float | 0.450000 | Camera blend to the screen and back. |
| `ViewDistance` | float | 300.000000 | Camera distance in front of the ops screen. |
| `MinViewDistance` | float | 120.000000 | Something built in front of the screen (a rack in the small garage) moves the camera closer: it stops in front of the first obstacle (Camera channel, players ignored), but never closer to the screen than this. |
| `ViewProbeRadius` | float | 12.000000 | Radius of the probe that looks for obstacles between the screen and the camera (also the camera's distance from them). |
| `ViewHeight` | float | 10.000000 | Camera height above the screen center. |
| `ViewLookHeight` | float | 25.000000 | The camera looks at this point above the screen center (above ViewHeight = it looks up a little; the panel covers the bottom). |
| `ViewLateralShare` | float | 0.300000 | 0 = every keyboard looks from the screen's middle, 1 = straight from in front of its own keyboard. |
| `ViewFieldOfView` | float | 90.000000 |  |
| `bHideOwnPawn` | bool | True | The own bean is hidden locally while the camera is at the screen (it would stand in the picture). |
| `WidgetClass` | TSoftClassPtr<UDCTOverdriveWidget> | (list / struct) | The minigame widget (WBP_DCT_Overdrive, baked by DCTBakeWidgets; the native layout without it). |
| `WidgetZOrder` | int | -1 | Viewport layer of the minigame; -1 = the windows' layer (DA_DCT_UIStyle, ZMenus). DataAI's bubble and the toasts are not drawn meanwhile. |
| `PerfectSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Minigame sounds (2D, the playing player only). Empty = silent. |
| `GoodSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `MissSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `CountdownSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Each "3 - 2 - 1" step. |
| `GoSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `ResultSound` | TSoftObjectPtr<USoundBase> | (list / struct) | The server confirmed the round ("+42 s overdrive"). |
| `StartedSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Every player when the overdrive starts (the toast has its own sound; empty = only that). |
| `EndedSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Every player when the overdrive runs out. |
| `StartedLineId` | name | OverdriveStarted | DataAI line when the overdrive starts (row of DT_DCT_DataAILines; nothing is said while the row does not exist). |
| `HintLineId` | name | OverdriveHint | DataAI's hint (once per session, a message + voice): after HintIdleSeconds in which every online rack worked on a project while nobody played (meter empty, no burst) - "Bored? The keyboards under the screen push the a... |
| `HintIdleSeconds` | float | 60.000000 |  |

### DCTPlatformSettings

The company's own AI platform (economy v3, UDCTPlatformComponent) - Project Settings -> Game -> DCT Platform: - users want TokensPerUser tok/s each; demand = (BaseDemand + what the marketing campaigns brought) x quality ^ QualityExponentDemand - users grow towards min(demand, capacity / TokensPerUser): GrowthPerMinute of the gap per minute, at least MinGrowthPerMinute; above that target (capaci...

| Field | Type | Default | What it does |
|---|---|---|---|
| `bEnabled` | bool | True |  |
| `FoundCost` | int | 10000 | Money it costs to found the platform (needs an own trained model). |
| `TokensPerUser` | float | 0.010000 | Tokens per second one user needs. |
| `BaseDemand` | float | 2500.000000 | Users who want the platform without marketing (at model quality 1; x LevelDemandScale of the company level). |
| `LevelDemandScale` | TArray | (list / struct) | 1.0 (Docs/Impl_1.0/01_Design.md 7b "platforms must matter"; log_market.md): the base demand x this at company level 1..12 (index 0 = L1; past the table: its last value). 1 up to L5 (the v3 balance), then the market gr... |
| `LevelPriceScale` | TArray | (list / struct) | 1.0 (as LevelDemandScale): the price per served token x this at company level 1..12 (bigger customers pay more per token). Kept below what a token earns on projects and low enough that renting / mining idle racks stil... |
| `QualityExponentDemand` | float | 2.000000 | Demand x model quality ^ this (a better model attracts more users). |
| `BasePrice` | float | 0.180000 | Dollars per served token at model quality 1. |
| `QualityExponentPrice` | float | 1.500000 | Price x model quality ^ this (a better model earns more per token). |
| `GrowthPerMinute` | float | 0.100000 | Users move this share of the gap to their target per minute. |
| `MinGrowthPerMinute` | float | 20.000000 | At least this many new users per minute while below the target. |
| `StartUsers` | float | 100.000000 | Users right after founding. |
| `ChurnPerMinute` | float | 0.350000 | Share of the users who were not served (empty token pool) that leaves per minute. |
| `ShrinkPerMinute` | float | 0.500000 | Above the target (capacity lowered): this share of the excess users leaves per minute. |
| `CampaignTypes` | TArray | (list / struct) | Campaign kinds (order = the cards in Agent Ops). |
| `CampaignSizes` | TArray | (list / struct) | Campaign sizes (order = the size buttons). |
| `ReachSpread` | float | 0.150000 | The reach of every campaign varies by this much (+-), on top of viral / flop. |
| `OrganicUsersPerPoint` | float | 5.000000 | Organic marketing (Docs/Staff.md): while no campaign runs, every point of the marketing team's work per second brings this many users per minute into a fading pool (OrganicHypeMinutes); OrganicCoreShare of them want t... |
| `OrganicHypeMinutes` | float | 15.000000 |  |
| `OrganicCoreShare` | float | 0.100000 |  |
| `MaintenanceBase` | float | 0.150000 | Stability: the load is MaintenanceBase + MaintenancePer10kUsers dev points per second per 10,000 users / MaintenanceScaleByLevel. The developers cover it first; stability moves (StabilityApproachPerMinute of the gap p... |
| `MaintenancePer10kUsers` | float | 0.600000 |  |
| `MaintenanceScaleByLevel` | TArray | (list / struct) | 1.0 (market review fix, log_market.md): the users count / this for the maintenance at company level 1..12 (index 0 = L1; past the table: its last value; 1 without one). The same as LevelDemandScale by default: the big... |
| `StabilityFloor` | float | 0.550000 |  |
| `StabilityApproachPerMinute` | float | 0.050000 |  |
| `StabilityRecoverPerMinute` | float | 0.250000 | C20 (2026-11-24): the same while it recovers (a hired developer shows within a few minutes, a lost one only slowly). |
| `CareBonusMax` | float | 0.350000 | C20 (2026-11-24): the developers' care - the dev points per second left over the load raise the price per token by CareBonusMax x left / (left + CareHalfPoints x sqrt(the level's MaintenanceScale)): the first develope... |
| `CareHalfPoints` | float | 2.000000 |  |
| `TokenCutPriceShare` | float | 0.250000 | C20 (2026-11-24): users pay for the answer, not for its tokens - a token cut (Smart caching, the performance sprints) raises the price per token x (1 / TokenFactor) ^ this. 0 = not at all (the price before: a shipped... |
| `SupportMaxPerMinute` | float | 650.000000 | C20 (2026-11-24): the floor of a small platform, so the first developer / marketer pays off right after founding: the developers sell paid support (SupportMaxPerMinute x left / (left + SupportHalfPoints), left = dev p... |
| `SupportHalfPoints` | float | 2.000000 |  |
| `SponsorMaxPerMinute` | float | 720.000000 |  |
| `SponsorHalfPoints` | float | 5.000000 |  |
| `SmallPlatformRevenue` | float | 3000.000000 |  |
| `StabilityDemandAtZero` | float | 0.700000 |  |
| `StabilityWarning` | float | 0.800000 | Below this stability DataAI says once that the platform needs developers. |
| `Features` | TArray | (list / struct) | The roadmap (order = the default order; the players pick the next one). |
| `SprintBaseCost` | float | 5000.000000 | After the roadmap: endless sprints, alternately a performance sprint (tokens per user x (1 - SprintTokenCut), at least MinTokensPerUserFactor in total) and a polish sprint (demand + SprintDemandBonus); each costs Spri... |
| `SprintCostGrowth` | float | 1.300000 |  |
| `SprintTokenCut` | float | 0.040000 |  |
| `SprintDemandBonus` | float | 0.040000 |  |
| `MinTokensPerUserFactor` | float | 0.500000 |  |
| `CapacityStep` | float | 5.000000 | Step of the capacity buttons in the console (tok/s). |
| `MaxCapacityShare` | float | 1.000000 | Highest capacity the console offers, as a multiple of the company's token production. |

### DCTRadiationSettings

1.0 radiation (Docs/Impl_1.0/01_Design.md section 5.4, decision 9: STAFF ONLY - the player gets no dose, bots are immune; Project Settings -> Game -> DCT Radiation). Every running micro reactor sends a dose over the floor: Dose(cell) = sum over the running reactors of ReactorStrength / (1 + d^2 / FalloffSquareMeters) x ShieldFactor ^ n d = the distance from the reactor's vessel to the cell cent...

| Field | Type | Default | What it does |
|---|---|---|---|
| `ReactorStrength` | float | 5.000000 | S: the dose right at a running micro reactor. |
| `FalloffSquareMeters` | float | 9.000000 | K (m^2): the dose halves at d = sqrt(K) (3 m with 9). Red ends at d = sqrt(K x (S / RedDose - 1)) = 6 m, yellow at 9 m. |
| `ShieldFactor` | float | 0.250000 | What one shield piece on the line lets through (0.25: each block / post quarters the dose). |
| `RedDose` | float | 1.000000 | Red zone from this dose: no workstation, seat, coffee machine, arcade or workbench; employees walk around it. |
| `YellowDose` | float | 0.500000 | Yellow (warning) zone from this dose: staff places allowed, YellowMoodPenalty at a desk there. |
| `MaxGridCells` | int | 40000 | The dose grid uses the build grid's cells (25 cm) over the location's floor; with more cells than this the cells are doubled (50 cm) until they fit. The Datacenter Hall (30 x 34 m) has 16,320 cells at 25 cm. |
| `SourceCheckSeconds` | float | 0.200000 | The machines look for a changed reactor / shield / running state this often (real seconds; a registry change is seen at once). |
| `GhostUpdateSeconds` | float | 0.100000 | The build ghost's zones (a reactor / shield moved around) are recomputed at most this often (real seconds). |
| `PlaceSampleStepCm` | float | 25.000000 | A staff place counts as standing in a zone when one of these sample points of its footprint does (cm apart, the build grid's cells). |
| `YellowMoodPenalty` | float | 10.000000 | Mood an employee loses while its desk - or the break spot (coffee machine, seat, arcade) / server workbench it is at - stands in the yellow (or, in an old save, the red) zone. Once, not per place. |
| `EntranceClearHalfCm` | float | 100.000000 | Half the side of the square around the location's entrance (ADCTLocation::GetEntranceLocation) that a reactor placed / moved or a shield moved / sold may not turn red: every employee walks in there, a red door leaves... |
| `NavTravelCost` | float | 25.000000 | Employees' walks (UDCTNavFilter_Staff): path cost multiplier inside the red zone. Only this filter has it - the area's own defaults are neutral (1 / 0), so other navigation queries (the PlayBot's player pawn, a ground... |
| `NavEnteringCost` | float | 400.000000 | The same walks: a fixed cost for entering a red area (path cost units = cm). |
| `NavBelowFloorCm` | float | 50.000000 | Red nav areas reach this far below / above the floor (cm). |
| `NavAboveFloorCm` | float | 250.000000 |  |
| `OverlayMaterial` | TSoftObjectPtr<UMaterialInterface> | (list / struct) | The floor overlay (translucent quads over the red / yellow cells; build ghost of a reactor / shield / staff place, the overlay key): unlit translucent material with the vector parameter "Color" and the scalar "Opacity... |
| `RedColor` | FLinearColor | (list / struct) |  |
| `YellowColor` | FLinearColor | (list / struct) |  |
| `RedOpacity` | float | 0.380000 |  |
| `YellowOpacity` | float | 0.240000 |  |
| `GradientMaterial` | TSoftObjectPtr<UMaterialInterface> | (list / struct) | 0.9.8 gradient overlay (user: "better radiation overlay with a gradient"): one quad over the floor whose texture holds one texel per zone cell, coloured by the dose (bilinear: smooth between the cells) - rebuilt only... |
| `bGradientOverlay` | bool | True |  |
| `RedCoreColor` | FLinearColor | (list / struct) | The gradient's colours: yellow runs from the UI style's Warning (zone edge) to its Mining orange (towards red), red from Danger (its edge) to this core colour at GradientPeakDose and above (next to the reactor). |
| `GradientPeakDose` | float | 4.000000 | Dose where the red ramp ends (the core colour / the highest opacity): 4 is ~1.5 m from one unshielded reactor. |
| `YellowOpacityRange` | FVector2D | (list / struct) | Opacity in yellow: X at the zone's outer edge, Y where it turns red. |
| `RedOpacityRange` | FVector2D | (list / struct) | Opacity in red: X at the red edge, Y at GradientPeakDose and above. |
| `ZoneEdgeOpacity` | float | 0.160000 | Extra opacity of a zone's border cells (a soft line where yellow / red begins). |
| `EntranceOpacity` | float | 0.750000 | The entrance frame (the square the build rules keep out of red, ADCTLocation::GetEntranceLocation +- EntranceClearHalfCm, the part inside the room) while a reactor / shield ghost or the overlay key shows the zones: th... |
| `EntranceLineCm` | float | 8.000000 |  |
| `OverlayHeightCm` | float | 1.200000 | The overlay lies this far over the floor (cm; over the clearance zones at 0.4, under the cables). |
| `GlowColor` | FLinearColor | (list / struct) | The reactor's glow ring and its glowing line (the art manifest's #59C8FF). |
| `GlowOffFactor` | float | 0.150000 | Share of the ring's glow while the reactor does not run (broken, stopped). |
| `SignColor` | FLinearColor | (list / struct) | The warning signs' stand-in plate colour (until the sign model is on the reactor's Blueprint). |

### DCTSlapSettings

The slap (patch 1.0.1 E8, Project Settings -> Game -> DCT Slap; Docs/Staff.md "Backpfeife"): range, timing, what it does to an employee (works faster for a minute, the mood drops a little, a cooldown per employee) and how a co-op friend staggers (look only). Full game only.

| Field | Type | Default | What it does |
|---|---|---|---|
| `Range` | float | 180.000000 | How far (cm, pawn to pawn) a slap reaches: arm's length in front of the bean. |
| `RangeSlack` | float | 60.000000 | The server allows this much more (the target moved while the request was on its way). |
| `AimSlack` | float | 25.000000 | The view line may pass a body this far beside its capsule and still pick it (without the aim on it). |
| `SlapperCooldown` | float | 0.800000 | Seconds between two slaps of one player (the swing has to finish). |
| `EmployeeWorkFactor` | float | 1.200000 | An employee works this much faster after a slap (output factor). |
| `BoostSeconds` | float | 60.000000 | For this long (staff clock: stands still while time is stopped). |
| `CooldownSeconds` | float | 60.000000 | The same employee can be slapped again after this long (not stackable: a slap before only gets a "Hey!"). |
| `MoodDrop` | float | 3.000000 | Mood points (0..100) lost at once. |
| `MoodTargetDrop` | float | 6.000000 | Mood points off its mood target, fading like the pizza's boost (DCT Staff MoodBoostMinutes): slapping every minute adds up. |
| `StaggerSeconds` | float | 1.500000 | A slapped player staggers this long (look only: the view and the body wobble, nothing else changes). Not slapped again meanwhile. |
| `KnockYaw` | float | 9.000000 | The slapped player's view: degrees it is knocked round (yaw) and tilted (roll) at most; scaled by the View bobbing setting. |
| `KnockRoll` | float | 7.000000 |  |
| `KnockSeconds` | float | 0.700000 | Round 4 (user: "Screen-Feedback fehlt"): the knock snaps in within ~30 ms, swings back once and settles within this many seconds (was the whole stagger, 1.5 s of slow sway). Scaled by the View bobbing setting like the... |
| `ShakeDegrees` | float | 2.200000 | Round 4: a short, fast shake on top of the knock (degrees pitch / yaw / roll at most, fading out over ShakeSeconds). |
| `ShakeOffset` | float | 1.200000 | Round 4: ... and this many cm the view itself jolts (sideways / up and down). |
| `ShakeSeconds` | float | 0.300000 |  |
| `ShakeFrequency` | float | 21.000000 | Round 4: how fast the shake rattles (Hz; three mixed frequencies around this one, so it reads as a jolt, not a wobble). |
| `bHitVignette` | bool | True | Round 4: the slapped player's screen edges flash white (soft glow from the edges and corners, stronger on the side the slap came from; never the middle of the screen). Only the slapped player's own first-person view.... |
| `VignetteStrength` | float | 0.850000 | Round 4: the glow's strength at the very edge (0..1; the corners a little more, the middle of the screen nothing). |
| `VignetteSideStrength` | float | 0.600000 | Round 4: extra glow on the side the slap came from (0..1). |
| `VignetteFadeIn` | float | 0.040000 | Round 4: the flash is fully there after VignetteFadeIn and gone (smoothly) after VignetteSeconds. |
| `VignetteSeconds` | float | 0.550000 |  |
| `StaggerYaw` | float | 18.000000 | The slapped player's body as the others see it: degrees it turns away / tilts at most. |
| `StaggerRoll` | float | 9.000000 |  |
| `WindUpSeconds` | float | 0.090000 | The swing: the hand goes out to the side for WindUpSeconds, lands at ImpactSeconds (sound, reaction), back at SwingSeconds. |
| `ImpactSeconds` | float | 0.170000 |  |
| `SwingSeconds` | float | 0.360000 |  |
| `FlinchSeconds` | float | 0.800000 | A slapped employee flinches (turns its head and body away) this long, this far. |
| `FlinchYaw` | float | 26.000000 |  |
| `FlinchRoll` | float | 7.000000 |  |
| `SlapSound` | TSoftObjectPtr<USoundBase> | (list / struct) | 3D at the slapped face (MetaSound built by DCTSetupAudio from ArtSource/Scripts/make_slap_wav.py's waves). |
| `SlapEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | The impact at the hit point (Niagara, built by DCTSetupVFX: white toon flash, streaks, ring, puffs; every machine except the slapped player's own view - it only gets the knock and the sound). Played with its +Z along... |
| `EffectSurfaceOffset` | float | 4.000000 | Round 3: the impact plays this far out of the body's surface (along its normal) - never inside the slapped bean. |
| `EffectSortPriority` | int | 10 | Round 3: translucency sort priority of the impact (drawn over other see-through things such as glass walls / other effects). |
| `HandSurfaceGap` | float | 5.000000 | Round 3: the slapping hand stops this far out of the hit point (the arm tip is round; it lands on the surface, not in it). |
| `HitMinHeight` | float | 60.000000 | The hit point follows the crosshair: where the view line meets the slapped bean's body, kept between these heights above its feet (in the bean's own pose: 44 = bottom of the torso, ~126 = eyes, 152 = top of the head).... |
| `HitMaxHeight` | float | 146.000000 |  |
| `bShowFirstPersonArm` | bool | True | Round 2: the slapper sees its own right arm swing in first person (owner-only copy of the body's arm - the rest of the body stays invisible; no other player sees it, they see the normal body). |
| `FirstPersonArmTail` | float | 0.160000 | The first-person arm stays this long after the swing while it drops back out of view (the reach blends out). |
| `FirstPersonSweepYaw` | float | 22.000000 | Extra turn of the first-person arm about its shoulder towards the middle of the view at the impact (degrees; the body's own reach may not cross the chest, so the hand would stay at the right edge). Others never see th... |
| `FirstPersonArmOffset` | FVector | (list / struct) | Shift of the first-person arm in the body's space (X forward, Y right, Z up) so more of it shows in the view. |
| `FirstPersonStumpRadius` | float | 14.000000 | Round 3 (high field of view showed the arm's cut end): the shoulder end of the first-person arm - everything within this radius of the shoulder joint (the collapsed body, the shoulder loops, the sleeve's cut) - is kep... |
| `FirstPersonEdgeMargin` | float | 4.000000 | ... with this many degrees to spare beyond the view's edge (camera lag of one frame, view bobbing / knock roll). |
| `FirstPersonMinEyeDistance` | float | 24.000000 | Round 4 (user: "man kann noch immer manchmal in seinen eigenen Arm reingucken"): no part of the first-person arm's surface ever comes closer to the eye than this (cm) - checked every frame against the real pose and ca... |
| `FirstPersonArmRadius` | float | 11.000000 | Round 4: the arm's radius for that check (the bean's arm is ~9 cm thick at the shoulder, plus the sleeve of a top). |
| `SwingMinEyeDistance` | float | 50.000000 | Round 4: the slap's aim point (every machine) is kept at least this far from the slapper's eyes, so the arm never points back at its face. |

### DCTStaffSettings

The team (Project Settings -> Game -> DCT Staff; Docs/Staff.md): roles, levels, traits, hiring, the copilot, energy and mood, breaks, the project managers' planning, research, the team events. Numbers live here (C++ defaults in DCTStaffSettings.cpp); the platform side of marketing and development is in DCT Platform.

| Field | Type | Default | What it does |
|---|---|---|---|
| `bEnabled` | bool | True |  |
| `Roles` | TArray | (list / struct) | Indexed by EDCTStaffRole. |
| `Levels` | TArray | (list / struct) | Junior, Mid, Senior, Lead. |
| `Traits` | TArray | (list / struct) |  |
| `StarOutputBase` | float | 0.700000 | Output x (StarOutputBase + StarOutputStep x stars), salary x (StarSalaryBase + StarSalaryStep x stars). |
| `StarOutputStep` | float | 0.100000 |  |
| `StarSalaryBase` | float | 0.850000 |  |
| `StarSalaryStep` | float | 0.075000 |  |
| `CandidatesPerRole` | int | 2 | Candidates per role that can be hired. |
| `CandidateMinutes` | float | 6.000000 | A candidate takes another offer after this many minutes (a new one applies). |
| `HireFeeMinutes` | float | 2.000000 | Signing bonus / severance in minutes of the salary. |
| `SeveranceMinutes` | float | 1.000000 |  |
| `HeadhunterCost` | int | 500 | Fresh candidates for every role at once. |
| `FirstNames` | TArray | (list / struct) | First names (a random one, unique in the team). |
| `NoCopilotFactor` | float | 0.700000 | Output x this while the token pool cannot serve the copilots. |
| `MoodFactorMin` | float | 0.700000 | Output x lerp(MoodFactorMin, MoodFactorMax, mood / 100). |
| `MoodFactorMax` | float | 1.400000 |  |
| `StepSeconds` | float | 0.500000 | Seconds between two staff steps (server). |
| `EnergyDrainPerMinute` | float | 4.000000 | Energy lost per minute of work; below BreakBelow a break starts, at BreakUntil it ends. |
| `BreakBelow` | float | 30.000000 |  |
| `BreakUntil` | float | 95.000000 |  |
| `CoffeeRefillPerMinute` | float | 110.000000 | Energy per minute at the break spots (coffee in hand, on a seat, at the arcade, napping at the desk). |
| `SeatRefillPerMinute` | float | 70.000000 |  |
| `ArcadeRefillPerMinute` | float | 65.000000 |  |
| `DeskNapRefillPerMinute` | float | 40.000000 |  |
| `BreakRadius` | float | 3500.000000 | Break spots farther from the desk than this are not used. |
| `CoffeeMakeSeconds` | float | 4.000000 | Seconds at the coffee machine (getting the cup). |
| `ExhaustedBelow` | float | 10.000000 | Below this energy the output halves (exhausted, e.g. after a hackathon). |
| `BaseMood` | float | 55.000000 |  |
| `DecorRadius` | float | 600.000000 | Decoration within DecorRadius of the desk: each piece adds DecorMood, up to DecorMoodMax. |
| `DecorMood` | float | 2.000000 |  |
| `DecorMoodMax` | float | 12.000000 |  |
| `CoffeeMood` | float | 8.000000 | A coffee machine / seats / an arcade within BreakRadius. |
| `SeatMood` | float | 4.000000 |  |
| `ArcadeMood` | float | 6.000000 |  |
| `OfflineMoodPenalty` | float | 25.000000 | Its workstation without power / network; energy below ExhaustedBelow x 2. |
| `TiredMoodPenalty` | float | 10.000000 |  |
| `MoodApproachPerMinute` | float | 0.250000 | Share of the gap to the target the mood closes per minute. |
| `ViralMood` | float | 10.000000 | A viral hit of the company (product or campaign) cheers everyone up (fades like the pizza). |
| `MoodBoostMinutes` | float | 6.000000 | Minutes until a mood boost has faded to about a third. |
| `QuitBelow` | float | 20.000000 | Below QuitBelow for QuitAfterMinutes: each minute QuitChancePerMinute that it quits. |
| `QuitAfterMinutes` | float | 3.000000 |  |
| `QuitChancePerMinute` | float | 0.200000 |  |
| `PlanSeconds` | float | 2.500000 | Seconds a Junior plans an update / a launch (divided by its output). C20 (2026-11-24): 25 -> 15; 0.9.5 (A11, "3x faster"): 15 -> 5; playtest 2026-12-04 ("double project manager speed"): 5 -> 2.5 (with the token wait a... |
| `UpdateCycleSeconds` | float | 300.000000 | C20: the size of their updates is the biggest one the tokens pay whose work fits into this many seconds divided by the number of managed products (all online project racks, clamped to UpdateMinWorkSeconds .. UpdateMax... |
| `UpdateMinWorkSeconds` | float | 20.000000 |  |
| `UpdateMaxWorkSeconds` | float | 120.000000 |  |
| `LaunchMaxWorkSeconds` | float | 150.000000 | C20: the same for their launches (the biggest affordable size whose work fits into this on all online project racks). |
| `RichTokenShare` | float | 0.500000 | C20: the pool holds at least this share of the token storage: the work limits above x RichWorkFactor (bigger projects use the tokens up). |
| `RichWorkFactor` | float | 2.500000 |  |
| `UpdateTokenWaitSeconds` | float | 6.500000 | C20: a due update saves up tokens for its size at most this long (since it became due), then it starts with the size the tokens pay. 0.9.5 (A11): 40 -> 13; playtest 2026-12-04 (managers twice as fast): 13 -> 6.5. |
| `AgiSavingWorkFactor` | float | 0.400000 | C20: while Project AGI saves tokens (its Data stage, the token storage can hold the target) the work limits x this and no launches - they leave the rest of the production in the pool. |
| `QuietUpdateSeconds` | float | 20.000000 | C20: "Update ready" toasts of a managed product stay quiet while its update is at most this long due (its manager is on it). 0.9.5 (A11): 120 -> 40 (the managers plan 3x faster); playtest 2026-12-04: 40 -> 20 (twice a... |
| `TokenReserveShares` | TArray | (list / struct) | Share of the token pool kept by each reserve choice (Team -> Rules). |
| `UpdateHypeLostShares` | TArray | (list / struct) | Share of its hype a product must have lost before a manager updates it, by choice (Team -> Rules "Update at impact": named by the update impact it gives). |
| `LaunchMinIdleRacks` | int | 1 | Their launches only start while at least this many racks are online and idle (or nothing else waits; 0.9.5: by weight, a mainframe 2). |
| `TrainingBoostPerPoint` | float | 0.100000 | Training work rate x (1 + this x research points per second), at most TrainingBoostMax. |
| `TrainingBoostMax` | float | 2.000000 |  |
| `FineTunePerPoint` | float | 0.000030 | Without a training: the best own model gains this much quality per research point, at most FineTuneMax per model. |
| `FineTuneMax` | float | 0.150000 |  |
| `OpsPlanSeconds` | float | 12.000000 | Seconds a Junior plans one move - an offer, a group switch, a coin choice, a sale (divided by its output: more / better ones react faster). |
| `OpsScanSeconds` | float | 2.000000 | The team looks at the racks, the cloud board and the wallets this often (staff clock). |
| `OpsSwitchRatios` | TArray | (list / struct) | Team -> Rules "Switch when it pays": a group switch / an offer must pay at least this many times what the racks earn now (per rack-minute, before power: racks draw the same in every mode). |
| `OpsHoldSeconds` | float | 20.000000 | A group switch waits until the other mode was better for this long (no flip-flop on price noise). |
| `OpsGroupCooldownSeconds` | float | 120.000000 | After a switch a group stays in its mode at least this long (the mining warm-up has to pay off). |
| `OpsCoinSwitchRatio` | float | 1.100000 | A mining group moves to another coin only when that coin pays this many times more (a pool switch mines nothing for a moment). Wave 3 balance: 1.1 (sim v4 moves a rack's coin for +10 %). |
| `OpsMinProjectRacks` | int | 2 | A group goes to Mining only while at least this many running racks of other groups stay on projects (the project managers launch only with idle project racks: all racks mining would stop the projects for good). |
| `OpsIdleTokenShare` | float | 0.500000 | A Projects rack without project work (no project wants it) counts at this share of the projects value while the token storage has room: its tokens still wait for a project. In a full storage it makes nothing (0). |
| `OpsBusyRackFactor` | float | 1.250000 | A rack a contract pulls off its project work counts at this many times its project value (the project slows down). |
| `OpsSlaLimits` | TArray | (list / struct) | Team -> Rules "Max SLA after outages": while the racks' uptime is below an offer's SLA (+ OpsSlaMargin) they only take offers up to this SLA. The last choice is the highest SLA there is (no limit). |
| `OpsSlaMargin` | float | 0.003000 |  |
| `OpsUptimeMinutes` | float | 10.000000 | The uptime of the compute racks (FDCTStaffSummary::OpsUptime) is averaged over about this long. |
| `OpsSellGains` | TArray | (list / struct) | Team -> Rules "Sell at": how far above its average mined price a coin must be before they sell (< 0 = at any price). |
| `OpsKeepShares` | TArray | (list / struct) | Team -> Rules "Keep in the wallet": share of the newly mined coins they keep. |
| `OpsMinSaleMinutes` | float | 2.000000 | A sale waits until the coins to sell are worth this many minutes of that coin's mining income, at least OpsMinSaleDollars. |
| `OpsMinSaleDollars` | int | 1000 |  |
| `OpsMaxSlippage` | float | 0.010000 | They sell in parts: at most this slippage per sale, one sale per coin every OpsSaleCooldownSeconds. |
| `OpsSaleCooldownSeconds` | float | 45.000000 |  |
| `OpsDoneShowSeconds` | float | 10.000000 | The activity line (desk screens, Staff card) names the last move this long before it says what they watch again. |
| `OpsLogSize` | int | 6 | Entries of the replicated ops log (Team -> Rules, toasts). |
| `TechPlanSeconds` | float | 10.000000 | Seconds a Junior plans a blade job at its desk before it walks to the bench (divided by its output: better ones start sooner). The bench itself takes UDCTWorkbenchSettings::AutoBuildSeconds for a build, AutoRepairSwap... |
| `TechScanSeconds` | float | 2.000000 | The team looks at the blueprints' spares, the faulty blades and the workbenches this often (staff clock; a world scan). |
| `TechStallSeconds` | float | 60.000000 | A bench job that has not moved on for this long (no power / network, the registry full) is left: back to the desk, the bench rests. |
| `TechBenchRestSeconds` | float | 60.000000 | A workbench they left a stalled job at is not used again for this long. |
| `TechRetrySeconds` | float | 45.000000 | A blueprint / faulty blade the bench refused (money, a locked part, the chassis level) is not tried again for this long. |
| `TechReachRadius` | float | 4000.000000 | Shelves (finished blades) and faulty blades (repairs) count within this distance of the workbench / the desk. |
| `TechHandReach` | float | 220.000000 | At a shelf / a blade on the floor: they take or put it within this distance (2D) of it. |
| `TechFloorOffset` | float | 140.000000 | No shelf with an empty compartment: the finished blade is put down this far beside the bench's work spot (the bench is 200 cm wide). |
| `TechStoreAttempts` | int | 3 | Shelves tried (full meanwhile) before a blade goes onto the floor next to the bench. |
| `TechDoneShowSeconds` | float | 10.000000 | The activity line (desk screens, Staff card) names what they just did / why they stopped this long. |
| `PizzaLevel` | int | 2 |  |
| `PizzaBaseCost` | int | 300 |  |
| `PizzaCostPerPerson` | int | 40 |  |
| `EventEarningsShare` | float | 0.150000 | Playtest 2026-12-04 ("cost of events ... 15 % of what you earn per minute"): pizza and hackathon cost this share of the company's earnings per minute on top (ADCTGameState::GetEarningsPerMinute) - they stay a decision... |
| `PizzaMood` | float | 25.000000 | Mood points at once (and on the mood target, fading over MoodBoostMinutes). |
| `PizzaOutput` | float | 1.300000 | C20: the whole team's output x this for PizzaSeconds (on top of the mood). 1 = no boost. |
| `PizzaSeconds` | float | 240.000000 |  |
| `PizzaCooldownMinutes` | float | 8.000000 |  |
| `HackathonLevel` | int | 3 |  |
| `HackathonBaseCost` | int | 500 |  |
| `HackathonCostPerPerson` | int | 120 | Per developer / researcher. |
| `HackathonOutput` | float | 2.500000 |  |
| `HackathonSeconds` | float | 120.000000 |  |
| `HackathonEnergy` | float | 35.000000 | Energy it costs afterwards. |
| `HackathonCooldownMinutes` | float | 12.000000 |  |
| `PoachLevel` | int | 3 | Rivals try to hire someone away (Mid and up) about this often (sooner with a bad mood), from this company level. |
| `PoachMeanMinutes` | float | 25.000000 |  |
| `PoachDecisionSeconds` | float | 90.000000 |  |
| `PoachCounterRaise` | float | 0.250000 | A counter-offer pays this much more from now on (at most the pay cap, SalaryCapFactor) and cheers up. |
| `SalaryCapFactor` | float | 20.000000 | 0.9.5 (A10, playtest "employees earn 400k/min"): the pay cap - nobody earns more than this x the base salary of its job (level, role, stars, trait; ComputeSalaryCap). Counter-offers stop at it, rivals no longer try so... |
| `PoachCounterMood` | float | 10.000000 |  |
| `PoachLoyalMinutes` | float | 60.000000 | After a counter-offer the employee stays loyal this long: no rival tries them meanwhile (staff clock, pauses with the time stop). |
| `PoachRareFromPay` | float | 4.000000 | Well paid: from this salary (x the base salary of its job - level, role, stars, trait) rivals rarely bother (Discord 2026-11-13: "after 1k a minute or 4/5x base salary the offers are way way slower"). 0.9.5: the raise... |
| `PoachRareChance` | float | 0.150000 | ... and a rival's try that picks such an employee only goes through with this chance (else nobody gets an offer that time). |
| `RivalNames` | TArray | (list / struct) |  |
| `EmployeeClass` | TSoftClassPtr<ADCTEmployee> | (list / struct) | The employee pawn (a Blueprint of ADCTEmployee can set its own; empty = ADCTEmployee). |
| `EmployeeMesh` | TSoftObjectPtr<USkeletalMesh> | (list / struct) | The employee body (same skeleton as the player: every player animation plays on it). |
| `HairMeshes` | TArray | (list / struct) | Hair pieces (character space, attached to the head bone): Look.Hair 1.. picks one, 0 = none. |
| `HairColors` | TArray | (list / struct) |  |
| `BaldChance` | float | 0.120000 | Chance of no hair at all. |
| `WalkSpeed` | float | 160.000000 | Walking speed (the player's walk: the animations' stride fits it). |
| `TagDistance` | float | 1400.000000 | The name tag shows within this distance of the viewer. |

### DCTSupplySettings

Supplies: the items, the shop, the parcel station and the returns chute (playtest 2026-10-18c). Project Settings -> Game -> DCT Supplies. Docs/Supplies.md.

| Field | Type | Default | What it does |
|---|---|---|---|
| `Items` | TArray | (list / struct) | Every item there is. |
| `BulkDiscount` | float | 0.200000 | Bulk crates: share off per piece against buying the content one by one (a crate's price = content price x BulkCount x (1 - this), computed when asked: GetPrice), the deposit of an empty crate (returns chute / taken ba... |
| `CrateDeposit` | int | 25 |  |
| `CrateMaxMass` | float | 60.000000 |  |
| `MaxRestockTarget` | int | 24 | Auto-restock: the highest target of a plain item, and of a crate rule (content units) in crates (target <= this x BulkCount). |
| `MaxRestockCrates` | int | 10 |  |
| `FreightDeliverySeconds` | float | 90.000000 | Freight: seconds of economy time until the truck is at the gate (standard / express; the express fee as for parcels). |
| `FreightExpressDeliverySeconds` | float | 40.000000 |  |
| `FreightSpots` | TArray | (list / struct) | The locations with a freight dock (Logistics Hall: in front of its middle sectional door; Datacenter Hall: the loading zone at its door). |
| `FreightDockCapacity` | int | 10 | Crates (any floor items) the dock's pad holds: the truck brings what fits, the rest waits for room (5 places x 2 layers). |
| `FreightDockClass` | TSoftClassPtr<ADCTFreightDock> | (list / struct) | The dock and the truck (Blueprints made by -run=DCTSetup10 step Freight; unset / missing: the native classes). |
| `FreightTruckClass` | TSoftClassPtr<ADCTFreightTruck> | (list / struct) |  |
| `TruckApproachDistance` | float | 2400.000000 | The truck (ADCTFreightTruck): it backs up from TruckApproachDistance out to the gate in TruckArriveSeconds (eased), its rear TruckGateGap from the gate's outside face (TruckInset > 0: that far in through the gate - th... |
| `TruckArriveSeconds` | float | 9.000000 |  |
| `TruckLeaveSeconds` | float | 7.000000 |  |
| `TruckUnloadInterval` | float | 0.700000 |  |
| `TruckWaitSeconds` | float | 2.000000 |  |
| `TruckGateGap` | float | 8.000000 |  |
| `TruckInset` | float | 0 |  |
| `StandardDeliverySeconds` | float | 45.000000 | Delivery: seconds of economy time (stopped time does not count) until an order is at the parcel station; express is faster and costs. |
| `ExpressDeliverySeconds` | float | 12.000000 |  |
| `ExpressFee` | int | 75 |  |
| `MaxItemsPerOrder` | int | 24 | One order holds at most this many items (all lines together). |
| `NewReturnShare` | float | 0.500000 | A new item handed back into the returns chute gives this share of its price back. |
| `BladeReturnShare` | float | 0.500000 | A server blade recycled at the returns chute (a player hands it in; bots and sales never take one): this share of what its working parts cost at the workbench comes back (a faulty blade's dead part gives nothing). The... |
| `DeliveryPortClass` | TSoftClassPtr<ADCTDeliveryPort> | (list / struct) | The parcel station (spawned by the server if the map has none) and where it stands: on the ops screen's wall, which every location shares. |
| `DeliveryPortTransform` | FTransform | (list / struct) |  |
| `ParcelStationDefinition` | TSoftObjectPtr<UBaquBuildableDefinition> | (list / struct) | 0.9.5 (C6): the station (with its returns chute) can be picked up with G and put anywhere on the floor of the company's current location (every location lies around the earlier ones) - not sold, not in the build menu.... |
| `ParcelStationUnlockPrice` | int | 250000 | The one-time price that unlocks moving the parcel station with G (FDCTSaveData::bParcelStationMoveUnlocked; 0 = always movable). |
| `RestockFromHallStage` | int | 1 | Auto-restock (keep N in stock) from this location on (0 garage, 1 warehouse ...) and how often it checks. |
| `RestockCheckSeconds` | float | 8.000000 |  |
| `WaterMainFromHallStage` | int | 1 | Water main from this location on (coolers with an inlet connect to it), the sewer from this one (since 2026-10-19 both with the warehouse: the liquid-cooled T4 racks of level 4 need water and a drain line there). |
| `SewerFromHallStage` | int | 1 |  |
| `bCoolersNeedWater` | bool | True | Coolers with water inlets only cool on a live water line and a live drain line (playtest 2026-11-07: a chiller ran just as well without them, nobody had to touch the new systems). Never in the demo: it has no location... |
| `WrongWaterShare` | float | 0.600000 | A machine on worse water than it needs (a CDU, a liquid-cooled rack's loop): it delivers only this share. |
| `MinConsumableMinutes` | float | 8.000000 | 1.0.2 review round (user 2026-12-14: "frühestens alle 8 Minuten, egal wie viele Verbraucher dahinter hängen"): one unit of a water stage's consumable (a cartridge, a membrane, one salt bag) lasts at least this long at... |
| `WaterPerCoolingKW` | float | 0.500000 | 1.0 water budget (Docs/Impl_1.0/01_Design.md section 5.2, DCTWaterBudget): litres per minute a water-fed cooler (chiller, CDU, immersion tank) draws from the location's water main per kW of cooling it delivers. The ma... |
| `MinWaterPressure` | float | 0.100000 | The water pressure never drops below this share (an overdrawn main still gives every cooler a trickle). |
| `FilteredWaterIncidentFactor` | float | 0.850000 | Coolers and liquid-cooled rack loops on better water (Docs/Automation.md, "Wasserkette") get dirty this much as often: filtered (pre-filter), soft (softener: no lime), pure (reverse osmosis). Tap water = 1. |
| `TreatedWaterIncidentFactor` | float | 0.600000 |  |
| `PureWaterIncidentFactor` | float | 0.400000 |  |
| `WaterMainTransform` | FTransform | (list / struct) | Where the water main and the sewer stand (Docs/Automation.md): on the ops wall (x 1000) right of the parcel station, behind the garage's side wall (y 250) - so they appear with the warehouse. Their centres on a cell b... |
| `SewerTransform` | FTransform | (list / struct) |  |
| `DeliverySound` | TSoftObjectPtr<USoundBase> | (list / struct) | Sounds: delivery arriving (rollers), the shutter, an item taken / put, the returns chute. |
| `ShutterSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `PickUpSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `PutDownSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `ReturnSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `PourSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `PourSaltSound` | TSoftObjectPtr<USoundBase> | (list / struct) | A salt bag poured into the water treatment's brine tank. |
| `ThrowSeconds` | float | 0.420000 | Items on the floor (ADCTItemPile, physics): how long a throw flies, how far apart thrown items land. |
| `ThrowScatter` | float | 8.000000 |  |
| `PickUpRadius` | float | 55.000000 | E on an item takes the same items lying this close to it too (as many as the hands hold). |
| `KickStrength` | float | 0.600000 | A player walking into an item kicks it: its speed afterwards = this x the walking speed (heavier items less: / sqrt(kg)). |
| `LinearDamping` | float | 0.100000 | Physics of the items on the floor: damping, friction, bounce (a physical material set here wins over the two values). |
| `AngularDamping` | float | 0.800000 |  |
| `Friction` | float | 0.800000 |  |
| `Bounce` | float | 0.200000 |  |
| `PhysicalMaterial` | TSoftObjectPtr<UPhysicalMaterial> | (list / struct) |  |
| `ImpactSoundSpeed` | float | 90.000000 | An item hitting something this hard (cm/s) knocks (PutDownSound); softer touches are silent. |

### DCTUpgradeSettings

Project Settings -> Game -> DCT Upgrades: what upgrades to what. Price of an upgrade = price of the next step minus what was paid for the built one (selling pays that back in full, so upgrading is never more expensive than selling and buying the bigger one).

| Field | Type | Default | What it does |
|---|---|---|---|
| `Chains` | TArray | (list / struct) |  |

### DCTWhiteboardSettings

Drawable whiteboard (Project Settings -> Game -> DCT Whiteboard): markers, surface look, limits, the drawing view and its UI. The decoration item "Whiteboard" (ADCTWhiteboard, user 2026-10-10: "dass man am Whiteboard wirklich zeichnen kann"): E on either white face opens the drawing view; everyone sees the lines grow live, several players can draw at once, and the drawing is saved. Header only...

| Field | Type | Default | What it does |
|---|---|---|---|
| `MarkerColors` | TArray | (list / struct) | Marker colors (sRGB like the art: black #22252B, the board model's red / blue, green, orange, purple). Keys 1-N pick them. |
| `MarkerColorNames` | TArray | (list / struct) | Names of the colors above (tooltips), same order. |
| `MarkerWidths` | TArray | (list / struct) | Line widths of the markers in cm (fine, normal, bold; at most 4). The mouse wheel switches between them. |
| `DefaultColor` | int | 0 | Color / width the drawing view starts with. |
| `DefaultWidth` | int | 1 |  |
| `EraserRadius` | float | 4.000000 | Radius of the eraser (wipes every line it touches, cut exactly at its edge). |
| `MinPointSpacing` | float | 0.350000 | A new point of a line needs at least this distance to the last one (fewer points = less to send, store and save). |
| `RoundJointAngle` | float | 40.000000 | Lines that turn sharper than this get a round joint (Slate cuts sharp corners open). |
| `BoardColor` | FLinearColor | (list / struct) | The white of the board (sRGB like the model's white #E6E8EB, a touch lighter: the surface is unlit). |
| `SurfaceTint` | FLinearColor | (list / struct) | Multiplies the whole drawing surface (board and lines). The surface is an unlit world widget, so in a dim room it can look brighter than the lit frame around it - a grey tint below white evens that out. |
| `SurfaceMaterial` | TSoftObjectPtr<UMaterialInterface> | (list / struct) | Optional material for the surfaces instead of the engine's unlit widget material (e.g. a lit one): it has to take the texture parameter "SlateUI" (and may use TintColorAndOpacity), like every widget component material... |
| `PixelsPerCm` | float | 6.000000 | Resolution of the drawing surface (154 x 100 cm at 6 px/cm = 924 x 600 pixels per face). Applies when a board is built / loaded. |
| `RedrawRate` | float | 40.000000 | Most redraws per second of a surface while its lines change (an idle board is never redrawn). |
| `bDefaultDoodles` | bool | True | A newly built board shows the doodles printed on the model (bar chart + lines on the front) as real lines, so "Clear" removes them. |
| `MaxPointsPerBoard` | int | 16000 | Points per board (both faces). More: the oldest lines disappear first. |
| `MaxReplicatedBytes` | int | 40000 | Size of the whole drawing on the wire. A player who joins gets the board in one network packet bunch, which the engine caps at 64 KB (net.MaxConstructedPartialBunchSizeBytes) - this keeps it safely below; the oldest l... |
| `MaxPiecesPerBoard` | int | 1500 | Line pieces per board (both faces; dots and short dashes are a piece each). A player who joins gets every piece in one fast array update and "Clear" deletes a face's pieces in one; the engine closes the connection abo... |
| `PointsPerChunk` | int | 48 | A long line is stored as pieces of this many points (a growing line only re-sends its last piece). |
| `MaxPointsPerBatch` | int | 32 | Points the server takes per message (more are dropped). |
| `MaxPointsPerSecond` | float | 400.000000 | Points a player may add per second (budget, one second of burst). |
| `MaxErasePointsPerSecond` | float | 240.000000 | Eraser points a player may send per second. |
| `MinCommandInterval` | float | 0.200000 | "Clear" / "Undo" at most this often per player. |
| `MaxDrawDistance` | float | 550.000000 | A player farther away than this from the board center cannot draw (the drawing view closes, the server ignores the lines). Never less than the E reach + 150 cm (DCT Build Actions -> Reach), so lower values have no eff... |
| `SendInterval` | float | 0.050000 | The line being drawn goes to the server in small messages this often (others see it grow live). |
| `LocalStrokeTimeout` | float | 2.000000 | The drawer sees a line at once (prediction) until the server's copy is complete; if it never completes (refused, erased by someone in between) the prediction goes away this long after the line ended. |
| `CameraBlendTime` | float | 0.400000 | Camera blend to the board and back. |
| `ViewFieldOfView` | float | 60.000000 | Field of view while drawing (horizontal). The camera distance follows from it, the screen shape and the board size. |
| `ViewMargin` | float | 8.000000 | Free space around the board in the view. |
| `ToolbarScreenShare` | float | 0.130000 | Bottom share of the screen the toolbar covers: the board is framed above it. |
| `MinViewDistance` | float | 60.000000 | Something built in front of the board moves the camera closer, but never closer than this. |
| `ViewProbeRadius` | float | 10.000000 | Radius of the probe that looks for obstacles between board and camera. |
| `bHideOwnPawn` | bool | True | The own bean is hidden locally while drawing (it would stand in the picture). |
| `WidgetClass` | TSoftClassPtr<UDCTWhiteboardDrawWidget> | (list / struct) | Designer copy of the drawing toolbar (e.g. WBP_DCT_Whiteboard baked by DCTBakeWidgets from UDCTWhiteboardDrawWidget). Empty = the native layout (no asset needed). |
| `WidgetZOrder` | int | -1 | Viewport layer of the drawing view; -1 = the windows' layer (DA_DCT_UIStyle, ZMenus). DataAI's bubble and the toasts are not drawn meanwhile. |
| `GamepadCursorSpeed` | float | 900.000000 | Gamepad: speed of the marker cursor (left stick) across the screen. |
| `ClearConfirmSeconds` | float | 3.000000 | "Clear" asks once more; the second press has to come within this time. |
| `ToolSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Picking a color / width / the eraser (2D, the drawer only). Empty = silent. |
| `UndoSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Undo. |
| `ClearSound` | TSoftObjectPtr<USoundBase> | (list / struct) | The board was wiped. |

### DCTWorkbenchSettings

1.0 server workbench (ADCTServerWorkbench; Docs/Impl_1.0/01_Design.md 5.5, Docs/Impl_1.0/log_workbench.md): the levels of the two blade chassis, the times of the steps (burn-in, firmware flash, the technician's automatic build and repair), what the bench draws, how far its user may walk away. Project Settings -> Game -> DCT Workbench; every default is a member default (no ini section). The benc...

| Field | Type | Default | What it does |
|---|---|---|---|
| `BladeSLevel` | int | 10 | Company level of Blade S (1 CPU, 2 GPU, 2 RAM; design 1.1: L10 with the bench). |
| `BladeLLevel` | int | 11 | Company level of Blade L (2 CPU, 4 GPU, 4 RAM; design 1.1: L11). |
| `BurnInSeconds` | float | 20.000000 | Burn-in of a new blade (plan 5.5: "Burn-in 20 s: Lüfter drehen, LEDs laufen durch"). |
| `RepairBurnInSeconds` | float | 8.000000 | Short burn-in after a repair (the new part in a blade that was burned in once). |
| `FlashSeconds` | float | 10.000000 | Re-flashing a finished blade to another role (plan 5.5: "10 s neu flashen"). |
| `HarnessHoldSeconds` | float | 1.200000 | The hold step "plug the cables in" after the last part. |
| `AutoBuildSeconds` | float | 45.000000 | A technician's automatic build from a blueprint (ADCTServerWorkbench::StartBuild), all steps together: the parts one after the other, the cables (AutoCableSeconds) and the burn-in (BurnInSeconds) - the parts share wha... |
| `AutoCableSeconds` | float | 3.000000 |  |
| `AutoRepairSwapSeconds` | float | 4.000000 | A technician's repair: swapping the failed part (then the short burn-in, RepairBurnInSeconds). |
| `AutoAbandonSeconds` | float | 120.000000 | An automatic job nobody works on for this long (the technician was fired, went home, the save was loaded without him) becomes a normal job: a player can finish it by hand. |
| `IdleKW` | float | 0.200000 | Draw of the bench: idle / while it burns in or flashes (kW on its power line). |
| `WorkKW` | float | 1.500000 |  |
| `ViewReach` | float | 600.000000 | The bench view's requests (buy, flash, blueprints) are only taken from a player this close to the bench. |
| `LockReleaseDistance` | float | 800.000000 | The bench is someone's (one user at a time) until they walk farther away than this (the job stays: anyone may go on with it). |
| `HandOverReach` | float | 450.000000 | A finished blade goes straight into its maker's empty hands while they stand this close, else it waits on the bench. |
| `WorkSpotDistance` | float | 38.000000 | Where a technician (or a player) stands to work: this far in front of the bench's front edge (cm), on the floor (belly 34 cm, arms 41 cm). |
| `FanTurnsPerSecond` | float | 6.000000 | The burn-in hood's two fans while it burns in / flashes (turns per second; Custom Primitive Data 0 of the bench model). |
| `FitSeconds` | float | 0.450000 | A part moving from the tray into its holder (seconds). |

### DCTAudioSettings (look and sound)

Which sound plays for which game event (Project Settings -> Game -> DCT Audio). The sounds are MetaSound Sources in /Game/DCT/Audio (built by the DCTSetupAudio commandlet) and can be edited in the MetaSound editor: every one has exposed inputs (Volume, Pitch Min / Max, Waves, ...). Machine loops are Audio components of the machine Blueprints ("FanSound" / "WorkSound", parameters Running and Loa...

| Field | Type | Default | What it does |
|---|---|---|---|
| `ClickSound` | TSoftObjectPtr<USoundBase> | (list / struct) | ---- UI (2D) ----------------------------------------------------------------------------------------------------------------- |
| `HoverSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `TabSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Tab buttons (instead of the click). |
| `MenuOpenSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `MenuCloseSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `ErrorSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Error / warning toasts, refused build. |
| `ToastSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Info / success toasts (skipped when an event sound plays at the same time). |
| `MailSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `PurchaseSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Spending from a menu: project / update / training start, AI platform and campaigns, location move, rack parts. |
| `LevelUpSound` | TSoftObjectPtr<USoundBase> | (list / struct) | ---- Company events (2D) ----------------------------------------------------------------------------------------------------- |
| `ProjectDoneSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `ProjectViralSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `ProjectFlopSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `TrainingDoneSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `WallBreakSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Moving into a new location (3D at the local player, UDCTEffectsSubsystem). |
| `SnapSound` | TSoftObjectPtr<USoundBase> | (list / struct) | The build ghost moves to the next grid cell / snap point. |
| `GrabSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Something built is picked up to move it (G, UDCTBuildActionsComponent). |
| `PutBackSound` | TSoftObjectPtr<USoundBase> | (list / struct) | A picked up thing is put back where it stood (RMB / gamepad B; a window opening puts it back silently). |
| `RackOnSound` | TSoftObjectPtr<USoundBase> | (list / struct) | ---- World (3D) -------------------------------------------------------------------------------------------------------------- |
| `RackOffSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `CablePickUpSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `CablePlugSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Cable / cooling line connected to a rack (at the rack's port). |
| `CableDropSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `FootstepSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `JumpSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `LandSound` | TSoftObjectPtr<USoundBase> | (list / struct) |  |
| `FlashlightSound` | TSoftObjectPtr<USoundBase> | (list / struct) | Flashlight switched on / off (at the player, everyone hears it). |
| `WalkStride` | float | 28.000000 | Distance between two footsteps when walking / sprinting (half a gait cycle). Only without the animated character model (bean): the model's footsteps come from its animated feet (ADCTCharacter::ReportGait, cycle distan... |
| `SprintStride` | float | 60.000000 |  |
| `MinFootstepInterval` | float | 0.120000 | Shortest time between two footsteps of one character; closer steps stay silent. A safety net: a run cycle distance that does not match the sprint speed makes the feet (and with them the steps) far too fast. Walk ~0.18... |
| `MinFootstepTravel` | float | 15.000000 | A footstep only sounds after the character really moved this far since its last one (2D). Stuck against something, the movement keeps its walking speed and the legs keep going - the feet stay silent. Well below the sh... |
| `MinLandAirTime` | float | 0.250000 | A landing thuds only after at least this long in the air (a jump: ~0.9 s) or a drop of MinLandDrop. A moment off the edge of a strip or a box - or a capsule balancing on one, falling and landing again every few frames... |
| `MinLandDrop` | float | 25.000000 | ... or after falling at least this far (start of the fall to the landing). |
| `MinLandInterval` | float | 0.350000 | Shortest time between two landing sounds (and two jump sounds) of one character; closer ones stay silent. 0 = no limit. |
| `MainMenuMusic` | TSoftObjectPtr<USoundBase> | (list / struct) | Main menu / lobby (BaquSteamMP MainMenuMap). |
| `GameMusic` | TSoftObjectPtr<USoundBase> | (list / struct) | In the data center when Game Tracks is empty (the old MetaSound playlist). |
| `GameTracks` | TArray | (list / struct) | In the data center: the playlist (UDCTAudioSubsystem, shuffled, every track once before one repeats). A track always plays to the end of its file - short seamless loops in whole passes until Music Min Track Time - and... |
| `MusicTrackPlayer` | TSoftObjectPtr<USoundBase> | (list / struct) | Plays one track of Game Tracks: a MetaSound with a looping Wave Player on the input "Wave" (the main menu loop has one). |
| `MusicMinTrackTime` | float | 120.000000 | A track plays whole passes of its file until at least this long (a 72 s song: twice, an 18 s loop: 7 times). |
| `MusicCrossfadeTime` | float | 6.000000 | Crossfade between two tracks: the old one fades out over the last seconds of its last pass, the next one fades in meanwhile. |
| `HallAmbience` | TSoftObjectPtr<USoundBase> | (list / struct) | Room tone of the hall (in the data center). |
| `MusicFadeInTime` | float | 3.000000 |  |
| `VolumeMix` | TSoftObjectPtr<USoundMix> | (list / struct) | Mix that carries the player's volumes (class overrides are set at runtime). |
| `MusicClass` | TSoftObjectPtr<USoundClass> | (list / struct) |  |
| `EffectsClass` | TSoftObjectPtr<USoundClass> | (list / struct) |  |
| `InterfaceClass` | TSoftObjectPtr<USoundClass> | (list / struct) |  |
| `AmbienceClass` | TSoftObjectPtr<USoundClass> | (list / struct) |  |
| `PreloadSoundFolders` | TArray | (list / struct) | Every sound in these folders (and their subfolders) is loaded in the background at startup and stays loaded for the whole game (main menu and data center), so playing it never loads it in the middle of the game (a hit... |
| `PreloadEffectsFolder` | FDirectoryPath | (list / struct) | Every Niagara system in this folder (and its subfolders) is kept loaded the same way (UDCTSoundBankSubsystem): the first level-up, payout, build or sale effect never loads in the middle of the game. |

### DCTCinematicSettings (look and sound)

Project Settings -> Game -> DCT Cinematic Camera: the free camera for trailer shots (pause menu -> "Cinematic camera"). Movement and look are smoothed: the camera follows a target with a lag (exponential), so starts, stops and turns are soft.

| Field | Type | Default | What it does |
|---|---|---|---|
| `MoveSpeed` | float | 250.000000 | Flying speed at the start (mouse wheel / gamepad shoulders change it while flying). |
| `MinSpeed` | float | 20.000000 |  |
| `MaxSpeed` | float | 3000.000000 |  |
| `SpeedStep` | float | 1.250000 | Speed change per wheel notch / shoulder press (factor). |
| `FastMultiplier` | float | 3.000000 | Shift held. |
| `SlowMultiplier` | float | 0.300000 | Ctrl held. |
| `MoveLag` | float | 0.450000 | How far behind its target the camera position trails (seconds to cover ~63 %; 0 = no smoothing). Keys 1 / 2 change it. |
| `LookLag` | float | 0.300000 | The same for turning. Changes together with MoveLag (keeps the ratio). |
| `MaxMoveLag` | float | 3.000000 | Most smoothing the keys allow (MoveLag). |
| `MouseLookScale` | float | 2.500000 | Degrees per mouse unit (like the game's look; times the player's mouse sensitivity). |
| `GamepadLookSpeed` | float | 90.000000 | Degrees per second at full stick (times the player's gamepad sensitivity). |
| `MinFieldOfView` | float | 15.000000 |  |
| `MaxFieldOfView` | float | 110.000000 |  |
| `FieldOfViewStep` | float | 5.000000 | Zoom per Alt + wheel notch. |
| `bShowHelpOnStart` | bool | True | The controls are shown when the camera starts and stay until H / gamepad Y hides them (they never fade out on their own). |
| `HelpFadeSeconds` | float | 0.200000 | Fade when H shows / hides the help (0 = at once). |
| `bShowNametags` | bool | True | Nametags of the players in the shot (N / gamepad X switches them while flying; the choice is kept until the map changes). |
| `bShowOwnNametag` | bool | True | The own nametag too (it is hidden in first person). |

### DCTCodexSettings (look and sound)

Codex page of the company menu (1.0 design section 7, UI overhaul 03_Screens_CompanyB 2; Project Settings -> Game -> DCT Codex): one section per chain (basics, power, air, liquid, storage, automation, business). Each entry has a tip, short "How it works" steps and links to DataAI's lessons and the location milestones. The table names things, the levels come from the unlock table and the systems...

| Field | Type | Default | What it does |
|---|---|---|---|
| `Chains` | TArray | (list / struct) | The sections, in tab order. |

### DCTDataAISettings (look and sound)

Project Settings -> Game -> DCT DataAI.

| Field | Type | Default | What it does |
|---|---|---|---|
| `Lines` | TSoftObjectPtr<UDataTable> | (list / struct) | The lines (row structure FDCTDataAILine). |
| `AssistantName` | text | DataAI | Name shown with the subtitles and as the sender in the DataAI tab. |
| `VoiceClass` | TSoftObjectPtr<USoundClass> | (list / struct) | Sound class of the voice (volume "Voice" in the settings). |
| `VoiceGain` | float | 1.200000 | Volume of every line on top of the "Voice" setting (user 2026-12-06: the voice was about 20 % too quiet next to the rest; peaks 0.89). |
| `SubtitleHoldTime` | float | 1.500000 | The subtitle stays this long after the voice ended. |
| `SecondsPerCharacter` | float | 0.060000 | Without a voice: reading time per character. |
| `GapBetweenLines` | float | 1.000000 | Pause between two lines. |
| `SettleTime` | float | 2.000000 | Lines of priority 0 or lower wait this long before they are said, so a more important line of the same moment (same CooldownGroup) can take their place (the first launch: "A project just finished" makes way for the tu... |
| `MaxQueueWait` | float | 20.000000 | Lines of priority 0 or lower that waited longer than this are dropped (old news; the message stays in the DataAI tab). |
| `ResumeDelay` | float | 4.000000 | Loading a save / joining a game in the middle of the tutorial: DataAI reminds of the current goal after this many seconds. |
| `OverdriveReadyDelay` | float | 5.000000 | The overdrive meter is full but no agent works: DataAI says so after this many seconds (if it is still waiting then). |
| `MaxRoundHold` | float | 30.000000 | While this machine's player plays a keyboard round (countdown + round), lines up to RoundHoldPriority wait for its end - DataAI does not talk into the beat - at most this long (a round takes about 27 s). More importan... |
| `RoundHoldPriority` | int | 1 | Lines up to this priority wait for the end of a local keyboard round (see MaxRoundHold). |
| `MiningNegativeSeconds` | float | 60.000000 | 1.0 (wave 6): mining costs more power than it earns this long (all coins together, racks hashing): Mining_Negative. |
| `NetworkShareHint` | float | 0.500000 | 1.0 (wave 6): the company's hash is more than this share of a coin's network: Mining_NetworkShare (again only after it fell below 80 % of it). |
| `AgiRunSlowSeconds` | float | 60.000000 | 1.0 (wave 6 review): Project AGI's training run below its target speed this long (its clock stands still): Agi_RunSlow. |
| `AgiLaunchLateSeconds` | float | 600.000000 | 1.0 (wave 6 review): the AGI launch window has at most this long left ... |
| `AgiLaunchLateShare` | float | 0.800000 | ... and the users gained in it are below this share of the target: Agi_LaunchLate (once per window). |
| `TechStalledSeconds` | float | 30.000000 | 1.0 (wave 6 review): a technician's blade build at a workbench without power or network this long: Tech_Stalled. |
| `MusicDuck` | float | 0.450000 | Music volume while DataAI speaks (1 = no ducking). |
| `VoiceEffects` | TSoftObjectPtr<USoundEffectSourcePres... | (list / struct) | The mix of the voice (user 2026-10-09: no reverb - "einfach dass sich das wie so eine KI-Stimme anhoert, aber bisschen abgemischt"): a source effect chain on every DataAI line (a voice with an own chain keeps it). SEC... |

### DCTEffectsSettings (look and sound)

Which Niagara system plays for which game event (Project Settings -> Game -> DCT Effects). The systems themselves live in /Game/DCT/VFX and can be edited in the Niagara editor; machine effects (exhaust, steam, heat) are components of the machine Blueprints. Build / demolish effects are set in the BaquBuild settings.

| Field | Type | Default | What it does |
|---|---|---|---|
| `PayoutEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Project paid out normally (in front of the ops screen). |
| `ViralEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Project went viral. |
| `FlopEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Project flopped. |
| `LevelUpEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Company level-up (at the ops screen and at every player). |
| `SparksEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Cable plugged in, PSU overloaded, broken generator / pump (at its socket). Breakdown smoke / steam: Project Settings -> DCT Breakdowns. |
| `TrainingEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Rack working on a model training (User.SpawnRate). |
| `OverheatEffect` | TSoftObjectPtr<UNiagaraSystem> | (list / struct) | Rack throttled by missing cooling (User.SpawnRate). |
| `OverloadSparkInterval` | FVector2D | (list / struct) | Seconds between two spark bursts of an overloaded PSU (random in this range). |

### DCTGraphicsSettings (look and sound)

Graphics settings of the game (Project Settings -> Game -> DCT Graphics): the resolution scale slider, the first start (auto-detect), the default upscaler, the frame rate limits and which rows the settings menu shows. The player's own values live in UDCTUserSettings (GameUserSettings.ini). The screen percentage of every preset (Low / Medium / High / Epic / Cinematic) is PerfIndexValues_Resoluti...

| Field | Type | Default | What it does |
|---|---|---|---|
| `MinResolutionScale` | float | 50.000000 | Lowest value of the resolution scale slider (percent of the window resolution per axis). Below 50 % even TSR gets blurry. |
| `MaxResolutionScale` | float | 100.000000 | Highest value of the resolution scale slider (100 = native). |
| `ResolutionScaleStep` | float | 5.000000 | Step of the slider: dragging snaps to Min + n x Step (a preset's own value, e.g. 67, is shown as it is). |
| `bAutoDetectOnFirstStart` | bool | True | First start (and once for settings of an older game version, see UDCTUserSettings::CurrentGraphicsSettingsVersion): measure the PC with the engine's hardware benchmark and pick the preset (with its screen percentage).... |
| `MaxAutoDetectQuality` | int | 3 | Highest preset the auto-detect may pick (0 Low, 1 Medium, 2 High, 3 Epic) - also for the "Auto-detect quality" button. |
| `DefaultQualityLevel` | int | 3 | Preset of the first start without auto-detect and of "Reset page" (0 Low, 1 Medium, 2 High, 3 Epic). |
| `CompatibilityQualityLevel` | int | 1 | Preset of the first start in the compatibility mode (DCTCompatibility.h: Proton / Wine, -DCTSafeMode), which skips the auto-detect. |
| `SteamDeckQualityLevel` | int | 0 | Preset of the first start on a Steam Deck. |
| `IntegratedGpuMaxQuality` | int | 0 | 1.0.2: highest preset of the first start on a GPU built into the CPU (GRHIDeviceIsIntegrated: Intel UHD / Iris, small AMD APUs). Low switches Lumen off; with it such laptops hung their GPU on busy frames (a delivery c... |
| `bLowerQualityAfterGpuCrash` | bool | True | 1.0.2: after a GPU crash (the engine's crash report of the last run says GPUCrash) the next start lowers the preset one step (an integrated GPU: straight to IntegratedGpuMaxQuality) and the main menu says so. Crashes... |
| `GpuCrashMaxAgeDays` | int | 3 |  |
| `DefaultAntiAliasingMethod` | TEnumAsByte<EAntiAliasingMethod> | AAM_TSR | Upscaling / anti-aliasing until the player picks one in the settings (r.AntiAliasingMethod, set with game override priority in the game only - in the editor the project setting counts). TSR keeps a resolution scale be... |
| `LowPresetAntiAliasingMethod` | TEnumAsByte<EAntiAliasingMethod> | AAM_TemporalAA | The same default on the Low preset (2026-11-29 perf pass, hitch log of a laptop with Intel Iris Xe: 35-75 ms GPU a frame on Low). TAA upsamples too and costs less than TSR (RTX 3070 Ti, 1080p Low: GPU 2.29 -> 2.04 ms)... |
| `DefaultFrameRateLimit` | int | 0 | Frame rate limit until the player picks one: -1 = the display's refresh rate (the menu entry at or right above it, at most DefaultFrameRateLimitMax), 0 = none, else that many frames per second. Without a limit the gam... |
| `DefaultFrameRateLimitMax` | int | 60 | 1.0.1 (player reports "very high GPU load, hot PCs"): the display-refresh default (DefaultFrameRateLimit -1) is at most this; 0 = no cap. 1.0.0 gave 144 / 165 / 240 fps on fast monitors - on Epic a graphics card at fu... |
| `BackgroundFrameRateLimit` | int | 30 | Frame rate limit while the game's window is not in front (the lower of this and the player's own limit); 0 = none. |
| `MinimizedFrameRateLimit` | int | 10 | 1.0.1: frame rate limit while the window is minimized (nothing is drawn; the game still simulates); 0 = BackgroundFrameRateLimit. A host with guests connected never goes below BackgroundFrameRateLimit (the server's ti... |
| `MenuFrameRateLimit` | int | 60 | 1.0.1: frame rate limit in the main menu (3D scene), behind the loading screen, in the pause menu and while a full-screen window (company menu, Agent Ops, wardrobe, settings, save games) is open - the lower of this an... |
| `FrameRateLimits` | TArray | (list / struct) | Frame rate limits of the settings menu in this order (0 = no limit). |
| `bShowCinematicPreset` | bool | false | Offers the Cinematic preset (scalability level 4, very expensive). |
| `bShowFoliageQuality` | bool | false | Shows the Foliage quality row (the data center has no foliage). Hidden, it does not count for the preset either. |

### DCTGuideSettings (look and sound)

Guidance of the 1.0 levels (Project Settings -> Game -> DCT Guide; design 7): the next-level preview on the HUD and the Progress page, the level-up banner, the NEW tags of the build menu and the location milestones. Every number is a C++ default here (no ini entries).

| Field | Type | Default | What it does |
|---|---|---|---|
| `bMilestones` | bool | True | The milestones are checked and paid (off: the Locations page still lists them, nothing completes). |
| `Milestones` | TArray | (list / struct) | Six per location, in the order of the Locations page. |
| `IncomeReferencePerMinute` | TArray | (list / struct) | Income per minute of an engaged company at each level (index 0 = level 1; design 7b: L3 1.8k, L5 10k, L6 54k, L9 385k, L10-L11 1.1M, L12 3.1M; L4 and L7-L8 geometric between them, L1-L2 from the garage's investor bonu... |
| `FallbackMinutes` | float | 3.000000 | Minutes of income instead of an XP reward at the edition's last level, and the money of a wardrobe milestone without RewardAmount. |
| `MoneyRounding` | int | 100 | Money rewards are rounded to this. |
| `CheckSeconds` | float | 1.000000 | Seconds between two server checks (milestones, the NEW list). |
| `SummaryToastFrom` | int | 3 | This many or more milestones reached in one check (an older save loaded): one summary toast instead of one each. |
| `MilestoneSound` | TSoftObjectPtr<USoundBase> | (list / struct) | The small fanfare of a reached milestone (every machine, a company event: it mutes the toast sound around it). |
| `LocationPictureHeight` | float | 200.000000 | Not used any more: the location cards' pictures are 16:9 of the card's width (kept for ini files that set it). |
| `bNewTags` | bool | True | Build menu tiles say NEW until the company built the thing once. |
| `NewTagFromLevel` | int | 2 | Only things of this unlock level or later (a new company would see NEW on every tile of level 1). |
| `NextLevelChipItems` | int | 3 | Unlocks the HUD's next-level chip names (the most important first). |
| `NextLevelChipRefreshSeconds` | float | 0.250000 | Seconds between two updates of the HUD's next-level chip. |
| `LevelUpBannerSeconds` | float | 6.000000 | Seconds the level-up banner stays (without its fade in / out). |
| `LevelUpBannerFadeSeconds` | float | 0.250000 |  |
| `LevelUpBannerItems` | int | 8 | Unlock chips on the banner (more: "+N more"). |
| `LevelUpBannerWidth` | float | 640.000000 |  |
| `LevelUpBannerQueue` | int | 3 | Level-ups waiting for their banner (a dev grant through many levels: the last ones stay). |
| `bTutorialOutline` | bool | True | The tutorial guide's target in the world gets an outline (a socket: the socket, else the machine), local, next to its marker. |
| `TutorialOutlineStencil` | int | 3 | Its colour: the outline material's stencil (1 orange, 2 blue, 3 green, 4 red - M_DCT_PP_InteractionOutline has these four). |

### DCTLoadingScreenSettings (look and sound)

Project Settings -> Game -> DCT Loading Screen: timing, picture and tips of the loading screen.

| Field | Type | Default | What it does |
|---|---|---|---|
| `bEnabled` | bool | True |  |
| `MinShowSeconds` | float | 1.600000 | Shortest time on screen, so it never just flashes. |
| `SettleSeconds` | float | 0.800000 | Stays this long after the new map is ready (machines settle, the HUD builds, first frames render). |
| `MenuLobbyWaitSeconds` | float | 2.500000 | Main menu at the start of the game: BaquSteamMP reopens the menu as a lobby right away - wait this long for it. |
| `FadeOutSeconds` | float | 0.500000 |  |
| `NoTravelTimeoutSeconds` | float | 6.000000 | A start that never travels (start refused) hides the screen after this long. |
| `MaxShowSeconds` | float | 60.000000 | Safety: hidden after this long whatever happens. |
| `TipSeconds` | float | 7.000000 | Seconds per tip. |
| `Tips` | TArray | (list / struct) | One is picked at random; the next one follows after TipSeconds. |
| `TipIcons` | TArray | (list / struct) | Icon of each tip: what it is about (missing: the light bulb). |
| `BackgroundImage` | TSoftObjectPtr<UTexture2D> | (list / struct) | Picture behind everything (stretched to fill, darkened by BackgroundDim). None = navy gradient. |
| `BackgroundImages` | TArray | (list / struct) | Pictures of the game (UI list 2026-12-03: "die Screenshots jetzt im neuen Game"): each load shows the next one (starting at a random one). Empty: BackgroundImage. |
| `BackgroundDim` | float | 0.450000 | Darkening of the picture (0 = none, 1 = black). |

### DCTOverlaySettings (look and sound)

The overlay key (1.0 design section 7, Project Settings -> Game -> DCT Overlay; UDCTOverlaySubsystem): O cycles Off -> Power -> Air -> Water -> Radiation -> Rack modes. Local only, nothing here is replicated or saved. The colours are the UI style's tokens (legend and world the same); these are the thresholds, sizes and timings.

| Field | Type | Default | What it does |
|---|---|---|---|
| `RefreshSeconds` | float | 0.250000 | Seconds between two updates of the tints (cable loads, stage numbers, rack modes) while an overlay shows. |
| `GreenBelow` | float | 0.700000 | Power / air / water: a line is green below this share of what feeds it (power and air: kW through it / what the machine or the sized splitter behind it delivers; water: L/min through it / the water main's budget), yel... |
| `YellowBelow` | float | 0.950000 |  |
| `OtherLineDim` | float | 0.800000 | Lines of the other kinds step back towards OtherLineColor (0 = untouched, 1 = fully that colour). |
| `OtherLineColor` | FLinearColor | (list / struct) |  |
| `DrainAccent` | float | 0.600000 | Drain lines in the water view: their colour mixed this much towards the style's accent (live) - dead ones are grey. |
| `StageTextSizeCm` | float | 24.000000 | Stage numbers over the splitters: text height (cm), how far over the splitter's top, and up to which distance from the camera. |
| `StageTextAboveCm` | float | 14.000000 |  |
| `StageTextMaxDistanceCm` | float | 3000.000000 |  |
| `StageTextFallbackHeightCm` | float | 40.000000 | Over a splitter that has no visible model (cm above its origin). |
| `RackTintOpacity` | float | 0.320000 | Rack modes: opacity of the tinted box around each rack, and how far it stands out of the rack's model (cm). |
| `RackTintPaddingCm` | float | 3.000000 |  |
| `RackFallbackExtent` | FVector | (list / struct) | Half size and centre (rack space) of the box of a rack without a model. |
| `RackFallbackCenter` | FVector | (list / struct) |  |
| `TintMaterial` | TSoftObjectPtr<UMaterialInterface> | (list / struct) | Unlit translucent material with the vector "Color" and the scalar "Opacity" for the rack tints (used with instanced static meshes). Empty: the radiation overlay's (UDCTRadiationSettings::OverlayMaterial), then BaquBui... |
| `LabelZOrder` | int | -1 | Viewport layer of the HUD legend (its place comes from the HUD's zones); -1 = the HUD overlays' layer (DA_DCT_UIStyle, ZHudOverlay). |
| `OffNoticeSeconds` | float | 2.000000 | After a mode goes off (O past the last one, Shift + O, Escape) the legend says "Overlay off" this long, then hides. 0 = hides at once. |
| `ChipsRefreshSeconds` | float | 1.000000 | While the legend shows, the modes the company has (its chips) are checked this often (level-ups, a new hall). |

### DCTUISettings (look and sound)

Project Settings -> Game -> DCT UI.

| Field | Type | Default | What it does |
|---|---|---|---|
| `Style` | TSoftObjectPtr<UDCTUIStyle> | (list / struct) | The UI style asset (colors, fonts, sizes, icons, images). |

## Data assets (tweak target `asset:<path>`)

Besides every buildable below (`asset:/Game/DCT/Data/DA_Build_...`, `*` matches several), these game data assets can be tweaked:

| Asset | Kind |
|---|---|
| `/Game/DCT/Data/DA_DCT_BuildCatalog` | BaquBuildCatalog |
| `/Game/DCT/Data/DA_DCT_BuildStats` | DCTBuildStatsTable |
| `/Game/DCT/Data/DA_DCT_HardwareCatalog` | DCTHardwareCatalog |
| `/Game/DCT/Data/DA_DCT_ModelCatalog` | DCTModelCatalog |
| `/Game/DCT/Data/DA_DCT_Progression` | DCTProgressionCatalog |
| `/Game/DCT/Data/DA_DCT_ProjectCatalog` | DCTProjectCatalog |
| `/Game/DCT/Data/DT_DCT_DataAILines` | DataTable |

## Buildables

Use the asset name as `"base"` of a new buildable (buildables/*.json) or as a tweak target `asset:<path>`. Fields every buildable has:
`DisplayName`, `Description`, `MenuCategory`, `Cost`, `RefundFraction`, `bRemovable`, `bMovable`, `bAutoFootprint`.

| Asset | Name | Menu | Cost |
|---|---|---|---|
| `DA_Build_AirRepeater` | Air booster fan | Cable management | 200 |
| `DA_Build_ArcadeMachine` | Arcade machine | Decoration | 900 |
| `DA_Build_Barrier` | Barrier | Walls & dividers | 70 |
| `DA_Build_Bollard` | Bollard | Walls & dividers | 60 |
| `DA_Build_BotHub` | Bot Hub | Automation | 10000000 |
| `DA_Build_BotStation` | Bot station | Automation | 9000 |
| `DA_Build_BufferTank` | Buffer Tank | Cooling | 750000 |
| `DA_Build_CableJunction` | Cable junction | Cable management | 200 |
| `DA_Build_CableShelf` | Cable shelf | Cable management | 120 |
| `DA_Build_CableShelf_1x1` | Cable shelf 25 cm | Cable management | 30 |
| `DA_Build_CableTray` | Cable tray | Cable management | 60 |
| `DA_Build_CableTrayHigh` | High cable tray | Cable management | 80 |
| `DA_Build_CageCorner` | Cage corner | Walls & dividers | 80 |
| `DA_Build_CageCross` | Cage cross | Walls & dividers | 80 |
| `DA_Build_CageDoorway` | Cage doorway | Walls & dividers | 220 |
| `DA_Build_CageFence` | Cage fence | Walls & dividers | 180 |
| `DA_Build_CageFence25cm` | Cage fence 25 cm | Walls & dividers | 50 |
| `DA_Build_CageT` | Cage T-junction | Walls & dividers | 80 |
| `DA_Build_Chiller` | Chiller | Air | 7000 |
| `DA_Build_CoffeeCorner` | Coffee corner | Decoration | 600 |
| `DA_Build_CoolantCombiner` | Air combiner | Cable management | 900 |
| `DA_Build_CoolantDistributionUnit` | Coolant distribution unit | Cooling | 25000 |
| `DA_Build_CoolantJunction` | Air junction | Cable management | 250 |
| `DA_Build_CoolantManifold` | Air distributor 5 | Cable management | 350 |
| `DA_Build_CoolantManifold12` | Air distributor 12 | Cable management | 1200 |
| `DA_Build_CoolantManifold3` | Air distributor 3 | Cable management | 250 |
| `DA_Build_CoolantManifold8` | Air distributor 8 | Cable management | 500 |
| `DA_Build_CoolingPump` | Air handler | Air | 1500 |
| `DA_Build_CoolingTower` | Cooling Tower | Cooling | 1000000 |
| `DA_Build_CracUnit` | CRAC unit | Air | 4000 |
| `DA_Build_Crate` | Storage crate | Misc | 250 |
| `DA_Build_CryoPlant` | Cryo Plant | Cooling | 8000000 |
| `DA_Build_Desk` | Desk | Decoration | 400 |
| `DA_Build_DieselGenerator` | Diesel generator | Power | 2500 |
| `DA_Build_Doorway` | Doorway | Walls & dividers | 200 |
| `DA_Build_DrainCollector` | Drain Collector 5 | Water | 500 |
| `DA_Build_DrainCollector12` | Drain Collector 12 | Water | 1200 |
| `DA_Build_DrainCollector3` | Drain Collector 3 | Water | 350 |
| `DA_Build_DrainCollector8` | Drain Collector 8 | Water | 750 |
| `DA_Build_DrainJunction` | Drain junction | Cable management | 350 |
| `DA_Build_DrainRepeater` | Drain pump | Cable management | 300 |
| `DA_Build_FireExtinguisher` | Fire extinguisher | Decoration | 60 |
| `DA_Build_FloorLamp` | Floor lamp | Decoration | 120 |
| `DA_Build_FuelCell` | Fuel cell | Power | 70000 |
| `DA_Build_GasGenerator` | Gas generator | Power | 9000 |
| `DA_Build_GasTurbine` | Gas turbine | Power | 25000 |
| `DA_Build_GlassPartition` | Glass partition | Walls & dividers | 260 |
| `DA_Build_GlassPartition25cm` | Glass partition 25 cm | Walls & dividers | 70 |
| `DA_Build_HalfWall` | Half wall | Walls & dividers | 100 |
| `DA_Build_HalfWall25cm` | Half wall 25 cm | Walls & dividers | 30 |
| `DA_Build_HalfWallPost` | Half wall post | Walls & dividers | 80 |
| `DA_Build_HVCombiner` | HV Combiner | Power | 1000000 |
| `DA_Build_HVRepeater` | HV repeater | Cable management | 40000 |
| `DA_Build_ImmersionTank` | Immersion tank | Cooling | 80000 |
| `DA_Build_Mainframe` | Mainframe T6 | Racks | 9000000 |
| `DA_Build_MicroReactor` | Micro reactor | Power | 200000 |
| `DA_Build_MiniReactor` | Mini Reactor | Power | 1000000 |
| `DA_Build_MobileWhiteboard` | Whiteboard | Decoration | 180 |
| `DA_Build_MVCombiner` | MV Combiner | Power | 500000 |
| `DA_Build_MVRepeater` | MV repeater | Cable management | 4000 |
| `DA_Build_MVSwitchgear` | MV Switchgear 5 | Power | 7500 |
| `DA_Build_NetworkJunction` | Network junction | Cable management | 200 |
| `DA_Build_NetworkRepeater` | Network repeater | Cable management | 150 |
| `DA_Build_NetworkSwitch` | Network switch 5 | Cable management | 300 |
| `DA_Build_NetworkSwitch12` | Network switch 12 | Cable management | 1200 |
| `DA_Build_NetworkSwitch3` | Network switch 3 | Cable management | 200 |
| `DA_Build_NetworkSwitch8` | Network switch 8 | Cable management | 450 |
| `DA_Build_OfficeChair` | Office chair | Decoration | 120 |
| `DA_Build_OfficePartition` | Office partition | Walls & dividers | 120 |
| `DA_Build_OfficePartition25cm` | Office partition 25 cm | Walls & dividers | 35 |
| `DA_Build_ParcelStation` | Parcel station |  |  |
| `DA_Build_PipeShelf` | Pipe shelf | Cable management | 120 |
| `DA_Build_PipeShelf_1x1` | Pipe shelf 25 cm | Cable management | 30 |
| `DA_Build_Plant` | Potted plant | Decoration | 80 |
| `DA_Build_Plaque100M` | Plaque $100M | Decoration |  |
| `DA_Build_Plaque10M` | Plaque $10M | Decoration |  |
| `DA_Build_Plaque1B` | Plaque $1B | Decoration |  |
| `DA_Build_Plaque1M` | Plaque $1M | Decoration |  |
| `DA_Build_Plaque20M` | Plaque $20M | Decoration |  |
| `DA_Build_Plaque50M` | Plaque $50M | Decoration |  |
| `DA_Build_Plaque5M` | Plaque $5M | Decoration |  |
| `DA_Build_PlaqueAGI` | Plaque Project AGI | Decoration |  |
| `DA_Build_PowerCombiner` | Power combiner | Cable management | 900 |
| `DA_Build_PowerDistributor` | Power distributor 5 | Cable management | 300 |
| `DA_Build_PowerDistributor12` | Power distributor 12 | Cable management | 1200 |
| `DA_Build_PowerDistributor3` | Power distributor 3 | Cable management | 200 |
| `DA_Build_PowerDistributor8` | Power distributor 8 | Cable management | 450 |
| `DA_Build_PowerJunction` | Power junction | Cable management | 200 |
| `DA_Build_PowerRepeater` | Power repeater | Cable management | 150 |
| `DA_Build_Railing` | Safety railing | Walls & dividers | 90 |
| `DA_Build_Railing25cm` | Safety railing 25 cm | Walls & dividers | 25 |
| `DA_Build_RailingCorner` | Railing corner | Walls & dividers | 30 |
| `DA_Build_RailingCross` | Railing cross | Walls & dividers | 30 |
| `DA_Build_RailingT` | Railing T-junction | Walls & dividers | 30 |
| `DA_Build_RecycleBin` | Recycling bin | Supplies | 250 |
| `DA_Build_RepeaterCableShelf` | Line repeater cable shelf | Cable management | 800 |
| `DA_Build_RepeaterPipeShelf` | Line repeater pipe shelf | Cable management | 800 |
| `DA_Build_RepeaterShelf` | Line repeater shelf | Cable management | 800 |
| `DA_Build_RepeaterWallPipeShelf` | Line repeater wall pipe shelf | Cable management | 800 |
| `DA_Build_ReverseOsmosis` | Reverse Osmosis Unit | Water | 32000 |
| `DA_Build_ServerRack` | Starter rack | Racks | 2000 |
| `DA_Build_ServerRackT2` | Standard rack | Racks | 4000 |
| `DA_Build_ServerRackT3` | Enterprise rack | Racks | 12000 |
| `DA_Build_ServerRackT4` | HPC rack | Racks | 30000 |
| `DA_Build_ServerRackT5` | AI pod | Racks | 75000 |
| `DA_Build_ServerWorkbench` | Server Workbench | Racks | 2500000 |
| `DA_Build_ShieldBlock` | Shield Block | Walls & dividers | 20000 |
| `DA_Build_ShieldPost` | Shield Post | Walls & dividers | 10000 |
| `DA_Build_Sofa` | Sofa | Decoration | 500 |
| `DA_Build_SolarArray` | Solar array | Power | 20000 |
| `DA_Build_StorageRackS1` | Storage array | Storage | 15000 |
| `DA_Build_StorageRackS2` | All-flash array | Storage | 400000 |
| `DA_Build_StorageShelf` | Storage shelf | Decoration | 250 |
| `DA_Build_StripCurtain` | Strip curtain | Walls & dividers | 160 |
| `DA_Build_Substation` | Substation | Power | 3000000 |
| `DA_Build_SupplyShelf` | Supply shelf | Supplies | 400 |
| `DA_Build_TallPlant` | Fiddle-leaf fig | Decoration | 150 |
| `DA_Build_Transformer` | Transformer 50 kW | Power | 8000 |
| `DA_Build_TransformerLarge` | Transformer 160 kW | Power | 28000 |
| `DA_Build_Ups` | UPS 8 kW | Power | 3500 |
| `DA_Build_UpsLarge` | UPS 30 kW | Power | 14000 |
| `DA_Build_VendingMachine` | Vending machine | Decoration | 1200 |
| `DA_Build_Wall1m` | Wall 1 m | Walls & dividers | 150 |
| `DA_Build_Wall25cm` | Wall 25 cm | Walls & dividers | 40 |
| `DA_Build_Wall2m` | Wall 2 m | Walls & dividers | 280 |
| `DA_Build_Wall50cm` | Wall 50 cm | Walls & dividers | 75 |
| `DA_Build_WallPillar` | Wall post | Walls & dividers | 80 |
| `DA_Build_WallPipeShelf` | Wall pipe shelf | Cable management | 180 |
| `DA_Build_WallPipeShelf_1x1` | Wall pipe shelf 25 cm | Cable management | 45 |
| `DA_Build_WallPlaque100M` | Wall plaque $100M | Decoration |  |
| `DA_Build_WallPlaque10M` | Wall plaque $10M | Decoration |  |
| `DA_Build_WallPlaque1B` | Wall plaque $1B | Decoration |  |
| `DA_Build_WallPlaque1M` | Wall plaque $1M | Decoration |  |
| `DA_Build_WallPlaque20M` | Wall plaque $20M | Decoration |  |
| `DA_Build_WallPlaque50M` | Wall plaque $50M | Decoration |  |
| `DA_Build_WallPlaque5M` | Wall plaque $5M | Decoration |  |
| `DA_Build_WallPlaqueAGI` | Wall plaque Project AGI | Decoration |  |
| `DA_Build_WallRevenueBoard` | Revenue board | Decoration |  |
| `DA_Build_WallShelf` | Wall cable shelf | Cable management | 180 |
| `DA_Build_WallShelf_1x1` | Wall cable shelf 25 cm | Cable management | 45 |
| `DA_Build_WallSign` | Wall sign | Decoration | 150 |
| `DA_Build_Wardrobe` | Wardrobe | Decoration | 1500 |
| `DA_Build_WaterCombiner` | Water Combiner | Water | 900 |
| `DA_Build_WaterCooler` | Water cooler | Decoration | 150 |
| `DA_Build_WaterFilter` | Water Pre-filter | Water | 1200 |
| `DA_Build_WaterJunction` | Water junction | Cable management | 300 |
| `DA_Build_WaterManifold` | Water Manifold 5 | Water | 450 |
| `DA_Build_WaterManifold12` | Water Manifold 12 | Water | 1200 |
| `DA_Build_WaterManifold3` | Water Manifold 3 | Water | 300 |
| `DA_Build_WaterManifold8` | Water Manifold 8 | Water | 650 |
| `DA_Build_WaterRepeater` | Booster pump | Cable management | 250 |
| `DA_Build_WaterTreatment` | Water Softener | Water | 15000 |
| `DA_Build_Workstation` | Workstation | Company | 2500 |
| `DA_Part_cpu_epyc` | ENYX 9656 | CPU | 6000 |
| `DA_Part_cpu_epyc9965` | ENYX 9966 | CPU | 12000 |
| `DA_Part_cpu_ryzen5` | Ryven 5 7606 | CPU | 300 |
| `DA_Part_cpu_ryzen9` | Ryven 9 7959X | CPU | 700 |
| `DA_Part_cpu_threadripper` | Threadcutter 7979X | CPU | 2500 |
| `DA_Part_ctrl_ec` | Erasure-coding controller | RAM | 100000 |
| `DA_Part_ctrl_hba` | HBA controller | RAM | 800 |
| `DA_Part_ctrl_raid` | RAID controller | RAM | 30000 |
| `DA_Part_drive_hdd` | HDD 10 TB | RAM | 600 |
| `DA_Part_drive_nvme` | NVMe 40 TB | RAM | 40000 |
| `DA_Part_drive_ssd` | SSD 24 TB | RAM | 10000 |
| `DA_Part_gpu_1080` | GTR 1066 (used) | GPUs | 400 |
| `DA_Part_gpu_4070` | RXT 4069 | GPUs | 1200 |
| `DA_Part_gpu_4090` | RXT 4096 | GPUs | 3500 |
| `DA_Part_gpu_a100` | AX101 80GB | GPUs | 9000 |
| `DA_Part_gpu_b200` | BX201 | GPUs | 45000 |
| `DA_Part_gpu_b300` | BX301 | GPUs | 75000 |
| `DA_Part_gpu_h100` | HX101 | GPUs | 22000 |
| `DA_Part_psu_bronze` | 650 W Bronze | PSUs | 120 |
| `DA_Part_psu_gold` | 1200 W Gold | PSUs | 450 |
| `DA_Part_psu_platinum` | 2000 W Platinum | PSUs | 1200 |
| `DA_Part_psu_titanium` | 3500 W Titanium | PSUs | 3000 |
| `DA_Part_psu_titanium5k` | 5000 W Titanium | PSUs | 6500 |
| `DA_Part_psu_titanium6k` | 6000 W Titanium | PSUs | 9000 |
| `DA_Part_ram_16` | 16 GB DDR4 | RAM | 60 |
| `DA_Part_ram_32` | 32 GB DDR5 | RAM | 150 |
| `DA_Part_ram_64` | 64 GB DDR5 ECC | RAM | 380 |
| `DA_Part_ram_128` | 128 GB DDR5 ECC | RAM | 900 |
| `DA_Part_ram_256` | 256 GB DDR5 ECC | RAM | 2000 |

## Hardware parts

Use the id as `"base"` of a new part (parts/*.json). Only the stats of its category matter.
All fields (for `"set"`): `Id`, `DisplayName`, `ShortName`, `Category`, `Tier`, `Price`, `PowerWatts`, `TokensPerSecond`, `RamNeedGB`, `HashRate`, `RamGB`, `CpuMultiplier`, `MaxGpus`, `PsuCapacityWatts`, `PsuEfficiency`, `StorageTokens`, `FailWeight`, `SpareItem`, `FaultTolerance`, `RebuildSeconds`.

| Id | DisplayName | Tier | Price | PowerWatts |
|---|---|---|---|---|
| `cpu_ryzen5` | Ryven 5 7606 | 1 | 300 | 65.000000 |
| `cpu_ryzen9` | Ryven 9 7959X | 2 | 700 | 170.000000 |
| `cpu_threadripper` | Threadcutter 7979X | 3 | 2500 | 350.000000 |
| `cpu_epyc` | ENYX 9656 | 4 | 6000 | 360.000000 |
| `psu_bronze` | 650 W Bronze | 1 | 120 |  |
| `psu_gold` | 1200 W Gold | 2 | 450 |  |
| `psu_platinum` | 2000 W Platinum | 3 | 1200 |  |
| `psu_titanium` | 3500 W Titanium | 4 | 3000 |  |
| `gpu_1080` | GTR 1066 (used) | 1 | 400 | 180.000000 |
| `gpu_4070` | RXT 4069 | 1 | 1200 | 200.000000 |
| `gpu_4090` | RXT 4096 | 2 | 3500 | 450.000000 |
| `gpu_a100` | AX101 80GB | 3 | 9000 | 400.000000 |
| `gpu_h100` | HX101 | 4 | 22000 | 700.000000 |
| `gpu_b200` | BX201 | 5 | 45000 | 1000.000000 |
| `ram_16` | 16 GB DDR4 | 1 | 60 | 5.000000 |
| `ram_32` | 32 GB DDR5 | 1 | 150 | 6.000000 |
| `ram_64` | 64 GB DDR5 ECC | 2 | 380 | 8.000000 |
| `ram_128` | 128 GB DDR5 ECC | 3 | 900 | 10.000000 |
| `cpu_epyc9965` | ENYX 9966 | 5 | 12000 | 500.000000 |
| `psu_titanium5k` | 5000 W Titanium | 5 | 6500 |  |
| `ram_256` | 256 GB DDR5 ECC | 5 | 2000 | 14.000000 |
| `drive_hdd` | HDD 10 TB | 1 | 600 | 12.000000 |
| `drive_ssd` | SSD 24 TB | 1 | 10000 | 8.000000 |
| `drive_nvme` | NVMe 40 TB | 2 | 40000 | 12.000000 |
| `ctrl_hba` | HBA controller | 1 | 800 | 15.000000 |
| `ctrl_raid` | RAID controller | 1 | 30000 | 25.000000 |
| `ctrl_ec` | Erasure-coding controller | 1 | 100000 | 40.000000 |
| `gpu_b300` | BX301 | 5 | 75000 | 1300.000000 |
| `psu_titanium6k` | 6000 W Titanium | 5 | 9000 |  |

## Supply items

Use the id as `"base"` of a new item (items/*.json).
All fields (for `"set"`): `Id`, `Name`, `UsedName`, `EmptyName`, `WasteName`, `Description`, `Icon`, `Category`, `MaxCarry`, `SlotCapacity`, `Volume`, `bFillsShelfRow`, `ShelfRowMax`, `bUseShelfTurn`, `ShelfScale`, `bHeavy`, `CarryStyle`, `HandYaw`, `HandScale`, `Mass`, `EmptyMass`, `Price`, `EmptyPrice`, `UnlockLevel`, `UsedReturn`, `EmptyReturn`, `WasteReturn`, `BreakdownFactor`, `BulkOf`, `BulkCount`, `bFreight`.

| Id | Name | Category | Price | UnlockLevel |
|---|---|---|---|---|
| `Fuse` | Fuse | Power | 60 | 1 |
| `FuseHD` | Heavy-duty fuse | Power | 180 | 3 |
| `FuelFilter` | Fuel filter | Power | 45 | 1 |
| `AirFilter` | Air filter | Air | 35 | 1 |
| `Coolant` | Refrigerant | Air | 70 | 1 |
| `SaltBag` | Salt bag | Liquid | 25 | 5 |
| `ResinCartridge` | Resin cartridge | Power | 400 | 9 |
| `WaterCartridge` | Filter cartridge | Liquid | 40 | 3 |
| `RoMembrane` | RO membrane | Liquid | 600 | 9 |
| `BatteryPack` | UPS battery pack | Power | 350 | 2 |
| `FillPack` | Fill pack | Liquid | 2000 | 7 |
| `DriveHDD` | Spare HDD 10 TB | Storage | 600 | 5 |
| `DriveSSD` | Spare SSD 24 TB | Storage | 10000 | 7 |
| `DriveNVMe` | Spare NVMe 40 TB | Storage | 40000 | 8 |
| `BladeS` | Blade S | Storage |  | 10 |
| `BladeL` | Blade L | Storage |  | 11 |
| `Crate_AirFilter` | Bulk crate: 24 × Air filter | Bulk | 672 | 11 |
| `Crate_Fuse` | Bulk crate: 12 × Fuse | Bulk | 576 | 11 |
| `Crate_FuelFilter` | Bulk crate: 12 × Fuel filter | Bulk | 432 | 11 |
| `Crate_SaltBag` | Bulk crate: 6 × Salt bag | Bulk | 120 | 11 |
| `Crate_WaterCartridge` | Bulk crate: 12 × Filter cartridge | Bulk | 384 | 11 |
| `Crate_DriveHDD` | Bulk crate: 8 × Spare HDD 10 TB | Bulk | 3840 | 11 |
| `Crate_DriveSSD` | Bulk crate: 8 × Spare SSD 24 TB | Bulk | 64000 | 11 |
| `Crate_Coolant` | Bulk crate: 12 × Refrigerant | Bulk | 672 | 11 |
| `Crate_FillPack` | Bulk crate: 4 × Fill pack | Bulk | 6400 | 11 |
| `Crate_DriveNVMe` | Bulk crate: 8 × Spare NVMe 40 TB | Bulk | 256000 | 11 |
| `Crate_RoMembrane` | Bulk crate: 4 × RO membrane | Bulk | 1920 | 11 |
| `Crate_ResinCartridge` | Bulk crate: 8 × Resin cartridge | Bulk | 2560 | 11 |
| `Crate_BatteryPack` | Bulk crate: 3 × UPS battery pack | Bulk | 840 | 11 |
| `Crate_FuseHD` | Bulk crate: 12 × Heavy-duty fuse | Bulk | 1728 | 11 |

## Outfits

Use the id as `"base"` of a new wardrobe item (outfits/*.json).
All fields (for `"set"`): `Id`, `DisplayName`, `Description`, `Slot`, `Bone`, `Price`, `UnlockLevel`, `bTintable`, `DefaultColor`, `bPlayersOnly`, `bHidesHair`.

| Id | DisplayName | Price | UnlockLevel |
|---|---|---|---|
| `Cap` | Baseball cap | 300 | 1 |
| `Beanie` | Beanie | 250 | 1 |
| `BucketHat` | Bucket hat | 400 | 1 |
| `PartyHat` | Party hat | 150 | 1 |
| `PropellerCap` | Propeller cap | 800 | 2 |
| `ChefHat` | Chef's hat | 600 | 2 |
| `CowboyHat` | Cowboy hat | 1200 | 2 |
| `TopHat` | Top hat | 6000 | 4 |
| `VikingHelmet` | Viking helmet | 9000 | 5 |
| `Crown` | Crown | 40000 | 7 |
| `Sunglasses` | Sunglasses | 250 | 1 |
| `NerdGlasses` | Nerd glasses | 200 | 1 |
| `Mustache` | Mustache | 350 | 1 |
| `ClownNose` | Clown nose | 100 | 1 |
| `Aviators` | Aviators | 1500 | 2 |
| `PixelShades` | Pixel shades | 5000 | 3 |
| `Monocle` | Monocle | 8000 | 4 |
| `VRHeadset` | VR headset | 15000 | 5 |
| `BowTie` | Bow tie | 200 | 1 |
| `Tie` | Tie | 250 | 1 |
| `Scarf` | Scarf | 400 | 1 |
| `Lei` | Flower lei | 500 | 2 |
| `GoldChain` | Gold chain | 25000 | 6 |
| `Backpack` | Backpack | 600 | 1 |
| `Guitar` | Electric guitar | 4000 | 3 |
| `Cape` | Hero cape | 7500 | 4 |
| `Jetpack` | Jetpack | 20000 | 6 |
| `Wings` | Angel wings | 35000 | 7 |
| `TShirt` | T-shirt | 300 | 1 |
| `Hoodie` | Hoodie | 700 | 1 |
| `Sweater` | Knit sweater | 900 | 2 |
| `Hawaii` | Hawaiian shirt | 1200 | 2 |
| `LabCoat` | Lab coat | 1800 | 3 |
| `Suit` | Suit jacket | 12000 | 5 |

## Blueprint API

### DCT Mod Script (parent class of your script Blueprint)

Settings in the class defaults:

- `bRunOnClients` (bool, default false): Also run on co-op guests (default: only on the host, who owns the company).
- `TickInterval` (float, default 0): Seconds between two OnTick calls (0 = no OnTick).

Events and functions:

- **On Built(Actor: AActor*, Definition: UBaquBuildableDefinition*, Builder: APlayerController*)** (event): A thing was built (host). Builder: null for bots / restored things.
- **On Level Up(NewLevel: int)** (event): The company reached a new level (host).
- **On Machine Condition(Machine: ADCTUtilityActor*, NewCondition: byte, OldCondition: byte)** (event): A machine's condition changed (breakdown, repaired, ...). Condition = EDCTDeviceCondition as a number.
- **On Mod Started(bLoadedSave: bool)** (event): The game started: a new company (bLoadedSave false) or a loaded save. Mod data of the save is readable now.
- **On Mod Stopped()** (event): The game ends (back to the menu, quit).
- **On Money Changed(NewMoney: int, Delta: int)** (event): The company's money changed by Delta (host).
- **On Player Joined(Player: APlayerController*)** (event): A co-op player joined the game (host).
- **On Project Finished(ProjectName: text, bTraining: bool)** (event): A customer project or a training finished (host).
- **On Removed(Definition: UBaquBuildableDefinition*, Location: FVector, Refund: int)** (event): A thing was sold / removed (host).
- **On Saving()** (event): Right before the game is written to disk: put what must be kept into SetModData now.
- **On Tick(DeltaSeconds: float)** (event): Every TickInterval seconds while the game runs (set TickInterval in the class defaults; 0 = never).
- **Get Mod Id() -> text** (function): Id of the mod this script belongs to (mod.json "id").
- **Has Authority() -> bool** (function): This machine owns the company (host / single player). Money, XP, building: only there.

### DCT Mod Library (functions under "DCT | Mods")

#### DCT / Mods

- **Get Active Mods() -> TArray** (pure): The ids of every mod on in the running game, in load order.
- **Get Game Version() -> text** (pure): The game's version ("1.0.3").
- **Is Mod Active(ModId: text) -> bool** (pure): That mod is on in the running game (check before using another mod's content).

#### DCT / Mods / Company

- **Add Company Money(Amount: int) -> bool**: Host only. Amount > 0. Booked as "Other" in the finances.
- **Add Company XP(Amount: int)**: Host only.
- **Buy Hall Stage(Stage: int, bPutUpWalls: bool) -> Reason: text, bool**: Host only. Moves the company into location Stage (1 = the first one after the garage) with the checks of the Locations page: it is the next location, the level is high enough, the price is paid. False when refused, Reason says why (the menu's text). bPutUpWalls: the move dialog's option (walls behind what hangs on the old walls, at their price).
- **Get Built Actors(Definition: UBaquBuildableDefinition*) -> TArray**: Everything built of this definition (null: everything built).
- **Get Company Level() -> int** (pure): The company level (1 at the start).
- **Get Company Money() -> int** (pure): The company's money (every machine; replicated).
- **Get Hall Stage() -> int** (pure): The location the company is in: 0 = the garage, 1 = the first one after it, ... (every machine; replicated).
- **Spend Company Money(Amount: int) -> bool**: Host only. True if the company could pay Amount.

#### DCT / Mods / Content

- **Register Buildable(ModId: text, Definition: UBaquBuildableDefinition*, UnlockLevel: int, Category: text) -> bool**: Puts a buildable of the mod's content into the build menu while the mod is active (call it in OnModStarted, or name it in buildables.json "asset" so it is there before the save loads - needed when saves contain it). UnlockLevel <= 1: from the start.

#### DCT / Mods / Data

- **Get Mod Data(ModId: text, Key: text, Default: text) -> text** (pure): A value SetModData kept in this save (Default when there is none).
- **Get Mod Setting Bool(ModId: text, Key: text, Default: bool) -> bool** (pure): A yes / no setting of the mod (mod.json "settings" with "type": "bool").
- **Get Mod Setting Number(ModId: text, Key: text, Default: float) -> float** (pure): A player setting of the mod (mod.json "settings", changed on the Mods page).
- **Get Mod Setting String(ModId: text, Key: text, Default: text) -> text** (pure): A text / choice setting of the mod (mod.json "settings" with "type": "string" or "choice").
- **Get Mod Text(ModId: text, Key: text, Default: text) -> text** (pure): Text of the mod's lang/<language>.json (Default when missing).
- **Load Mod Image(ModId: text, RelativePath: text) -> UTexture2D***: A picture of the mod folder (png/jpg) as a texture.
- **Set Mod Data(ModId: text, Key: text, Value: text)**: A value the mod keeps in the save game (host; written with the next save).

#### DCT / Mods / Messages

- **Show Mod Toast(Text: text, bWarning: bool, bAllPlayers: bool)**: A toast at the screen's edge: on this machine, or (host, bAllPlayers) for everybody.

#### DCT / Mods / Values

- **Get Game Value(Target: text, Path: text) -> text**: Current value as text (empty when it does not resolve).
- **Set Game Value(Target: text, Path: text, Value: text, Op: text) -> bool**: Changes a value: Target like in tweaks ("settings:DCTSupplySettings", "asset:/Game/DCT/Data/DA_Build_X"), Path "A.B[2].C", Op set / mul / add, Value as text ("2.5", "true", "Name"). False + the reason in the log when it does not resolve.
- **Set Object Value(Object: UObject*, Path: text, Value: text, Op: text) -> bool**: Changes a value of one object (an actor, a component, a data asset). Remembered and put back like SetGameValue (actors: not).

### DCT Mod Events (world subsystem: Get World Subsystem > DCT Mod Events, then Bind Event)

- **OnBuilt**(Actor: AActor*, Definition: UBaquBuildableDefinition*, Builder: APlayerController*): A thing was built (host). Builder: null for bots / restored things.
- **OnRemoved**(Definition: UBaquBuildableDefinition*, Location: FVector, Refund: int): A thing was sold / removed (host).
- **OnLevelUp**(NewLevel: int): The company reached a new level (host).
- **OnMoneyChanged**(NewMoney: int, Delta: int): The company's money changed by Delta (host).
- **OnProjectFinished**(ProjectName: text, bTraining: bool): A customer project or a training finished (host).
- **OnMachineCondition**(Machine: ADCTUtilityActor*, NewCondition: byte, OldCondition: byte): A machine's condition changed (breakdown, repaired, ...); conditions as EDCTDeviceCondition numbers.
- **OnPlayerJoined**(Player: APlayerController*): A co-op player joined the game (host).
- **OnGameReady**(bLoadedSave: bool): The company is ready: new game or loaded save (host).
- **OnSaving**(): Right before the save is written (host).
- **Get Mod Events() -> UDCTModEvents***: The game's event hub: bind its events from any Blueprint (an actor, a widget) of your mod.
