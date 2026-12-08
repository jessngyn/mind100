# Mind 100

A multiplayer browser-based cooperative card game inspired by *The Mind*.

Work together to arrange randomly assigned numbers in ascending order, without speaking, signaling, or communicating.

## How to Play

### 1. Create or Join a Room
- One player creates a room.
- Share the 6-digit room code with everyone.
- Other players open the game website and enter the room code.
- The host starts the game once everyone has joined.

### 2. Receive Your Numbers

The number distribution depends on the number of players:

| Number of Players | Numbers Per Player | Total Numbers |
|---|---:|---:|
| 2 | 50 | 100 |
| 3–100 | 1 | Equal to player count |

- Numbers are randomly assigned from 1–100.
- Each player can only see their own number(s).
- Players must keep their numbers secret.

### 3. Play Silently
- Players decide when they think their number belongs in the sequence.
- Tap a number to play it.
- Played numbers appear in the shared game area.
- Continue until everyone has played all their numbers.

**No communication is allowed:**
- No talking.
- No texting.
- No gestures or hand signals.
- No showing your cards.
- No giving hints.

The challenge is to develop a shared sense of timing without communicating.

### 4. Win the Game

The group wins when all numbers have been played in ascending order.

For example:

`12 → 25 → 38 → 51 → 67 → 89`

If a player plays a number before a smaller number that has not yet been played, the sequence is incorrect.

## Game Rules at a Glance

- Minimum players: 2
- Maximum players: 100
- Number range: 1–100
- Communication: Not allowed
- Game mode: Cooperative
- Winning condition: All numbers played in ascending order

## Technical Details

- Browser-based; no app installation required.
- Players connect using a shared room code.
- Hosted using GitHub Pages.
- PeerJS handles peer-to-peer multiplayer connections.
- The room creator must keep their browser open throughout the game.
- Rooms are temporary and are not saved.

## Disclaimer

Mind 100 is an independent fan-made game inspired by the cooperative gameplay concept of *The Mind*. It is not affiliated with or endorsed by the original game's publisher.
