# Overhaul LightcycleAI — Aggressive Yet Survival-Aware Opponents

## Background

The game is a Tron/Slither.IO hybrid where the **score = kills − deaths**. The AI must prioritize **getting kills aggressively** while being careful not to die. There are 4 death conditions:
1. Hit the arena boundary
2. Run out of charge (energy drains continuously, spotlights recharge)
3. Hit another player's trail mesh (3-second tail)
4. Head-on collision with another player

The round is time-limited (1–5 minutes), so passivity is punished by the scoring system.

## Proposed Changes

### [MODIFY] [LightcycleAI.cs](file:///c:/Users/yossi/Lux-Drive/Assets/Scripts/LightcycleAI.cs)

This is a **complete rewrite** of the AI brain. Here's what changes and why:

---

### 1. Enhanced State Machine (4 States Instead of 2)

Current code has only `Hunting` and `Charging`. The new design adds two more tactical states:

| State | Trigger | Behaviour |
|---|---|---|
| **Hunting** | Energy > 50% and opponent nearby | Aggressively chase opponents, try to cut them off with trails |
| **Trapping** | Hunting + opponent within trail-cut range | Circle ahead of the opponent to lay a trail in their path |
| **Charging** | Energy < `panicThreshold` (30%) OR no spotlights nearby and energy < 60% | Beeline to the nearest spotlight |
| **Surviving** | Danger detected (near boundary, near trails, very low energy) | Pure avoidance — dodge everything, find safe space |

The state machine logic will run every decision step, not on random timers.

---

### 2. Richer Observations (27 floats → same vector size, better info)

The current 27-float observation vector is good, but the data quality can be improved:

| # | Observation | Floats | Rationale |
|---|---|---|---|
| 1 | Own energy ratio | 1 | Survival awareness |
| 2 | Own speed (is dashing?) | 1 | Context for energy burn decisions |
| 3 | Direction to nearest spotlight (x,z) + normalized distance | 3 | Charging navigation |
| 4 | Spotlight time remaining (normalized) | 1 | Urgency — don't go to a dying light |
| 5 | Direction to nearest opponent (x,z) + normalized distance | 3 | Hunting target |
| 6 | Opponent's forward direction (x,z) | 2 | **Predict where they're going** for interception |
| 7 | Position relative to boundaries (x/limit, z/limit) | 2 | Boundary danger |
| 8 | 7-direction raycasts × 2 (distance + isDeadly) | 14 | Obstacle avoidance — **dropped the "isPlayer" channel** and merged it, saving floats for opponent prediction |
| **Total** | | **27** | Same vector size as before |

> [!IMPORTANT]
> The observation vector size stays at **27 floats**, so the existing `BrainParameters` setup remains compatible. No retraining infrastructure changes needed.

---

### 3. Multi-Tier Reward Shaping — "Kill-First, Die-Never"

This is the most critical change. The current rewards are flat and don't create the aggressive-but-careful personality you want.

#### Reward Table

| Event | Reward | Rationale |
|---|---|---|
| **Kill an opponent** (their trail caused a death) | **+1.5** | Biggest positive signal — this is the primary objective |
| **Die** (any cause) | **−1.0** | Heavy penalty, but less than kill reward — net encourages calculated risk |
| **Survive per step** | +0.0001 | Tiny drip to prefer living over nothing |
| **Heading toward target** (dot > 0.7) | +0.0005 | Guide toward targets |
| **Gathering energy in spotlight** | +0.005 per frame | Teaches energy management (reduced from current 0.01) |
| **Energy critically low** (< 15%) | −0.002 per step | Punishes letting energy drop to danger zone |
| **Near boundary** (within warning zone) | −0.001 per step | Discourages wall-hugging |
| **Excessive spinning** (|steer| > 0.6) | −0.001 × magnitude | Anti-circle behaviour (kept from current) |
| **Dashing without target alignment** (dot < 0.5) | −0.001 | Don't waste dash energy randomly |
| **Closing distance to opponent while hunting** | +0.0003 | Reward approach behaviour |
| **Successfully dodged an obstacle** (was in danger, now clear) | +0.001 | Reward evasion skill |

> [!NOTE]
> The key insight: **kill reward (+1.5) > death penalty (−1.0)** means the AI will take risks to get kills, but the death penalty is still large enough to make it avoid *stupid* deaths. A kill-to-death ratio of ~1:1.5 is profitable.

---

### 4. Intelligent Heuristic (Expert Demonstration for Imitation Learning)

The `Heuristic()` method acts as the "expert teacher" when training via behavioral cloning or GAIL. The new heuristic will include:

- **Trail Interception Logic**: When hunting, predict where the opponent is heading and steer to lay trail **in front of them** rather than chase from behind
- **Spiral Avoidance**: When cornered near boundaries, execute a smooth U-turn instead of sharp turns
- **Spotlight Triage**: Pick the nearest spotlight, but skip spotlights that are in the shrink phase (using `LightSource.TimeRemaining`)
- **Danger-Aware Dashing**: Only dash when aligned with target AND not near obstacles AND energy > 40%

---

### 5. Movement & Combat Improvements

- **Opponent Forward Prediction**: The AI observes the opponent's `transform.forward`, allowing it to **lead the target** rather than chase where they *were*
- **Trail-Cut Maneuver**: When close to an opponent (< 15 units) and they're moving roughly perpendicular, the AI steers to cross their path — laying its own deadly trail in their way
- **Emergency Brake**: If a deadly trail is detected within 5 units straight ahead, apply maximum turn immediately

---

## Open Questions

> [!IMPORTANT]
> **Q1**: Should each AI personality vary in aggressiveness after this rewrite? Currently `RandomisePersonality()` randomizes wander amplitude, frequency, and aggressiveness. I plan to keep this so some AIs are more aggressive hunters and others are more cautious chargers. Does this match your vision?

> [!IMPORTANT]
> **Q2**: The current kill reward comes from [PlayerEnergy.cs line 221](file:///c:/Users/yossi/Lux-Drive/Assets/Scripts/PlayerEnergy.cs#L221) where `killerAI.AddReward(1.0f)` is called. I'll increase this to `1.5f` to match the new reward table. This requires a **1-line change in PlayerEnergy.cs**. Is that acceptable?

> [!IMPORTANT]
> **Q3**: The `LightSource` has a `TimeRemaining` property. I plan to observe this so the AI avoids going to lights that are about to die. This requires no code changes to `LightSource.cs` — just reading the existing public property. Does this sound good?

## Verification Plan

### Automated Tests
- Build the project in Unity to verify no compilation errors
- Run the game and observe AI behavior via Unity console logs
- Check that observation vector size matches BrainParameters (27 floats)

### Manual Verification
- Play against the AI in a live round — they should:
  - Aggressively pursue the player and other AIs
  - Attempt trail-cut maneuvers (crossing in front)
  - Disengage to charge when energy drops below 30%
  - Avoid boundaries and deadly trails
  - Not spin in circles
