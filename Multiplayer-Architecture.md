# Multiplayer Networking

- [Multiplayer Networking](#multiplayer-networking)
  - [Useful Resources](#useful-resources)
  - [Requirements](#requirements)
  - [Terminology](#terminology)
  - [Architecture](#architecture)
    - [Data Structure Samples](#data-structure-samples)
    - [Client Architecture](#client-architecture)
    - [Server Architecture](#server-architecture)
  - [Scenario Testing](#scenario-testing)
  - [Game State Construction](#game-state-construction)

## Useful Resources

- [Q3 UDP Architecture](https://web.archive.org/web/20190425175004/http://trac.bookofhook.com/bookofhook/trac.cgi/wiki/Quake3Networking), and [Another Analysis](https://fabiensanglard.net/quake3/network.php)
- [Q3 Source Code](https://github.com/id-Software/Quake-III-Arena/tree/master/code/cgame)
- [Source Engine Networking](https://developer.valvesoftware.com/wiki/Source_Multiplayer_Networking): note the interpolation, input prediction and lag compensation.
- [Prediction and Compensation Tutorial](https://www.gabrielgambetta.com/client-server-game-architecture.html)
- [UDP over SSH Tunnel](https://www.qcnetwork.com/vince/doc/divers/udp_over_ssh_tunnel.html)
- [Delta compression, interesting read](https://stackoverflow.com/questions/29310983/what-application-game-state-delta-compression-techniques-algorithm-do-exist)
- [`boost::asio` Tutorials](https://www.boost.org/doc/libs/1_74_0/doc/html/boost_asio/tutorial.html), and [Anatomy](https://www.boost.org/doc/libs/1_74_0/doc/html/boost_asio/overview/core/basics.html)
- [UDP Structure Overview](https://docs.microsoft.com/en-us/archive/msdn-magazine/2006/february/udp-delivers-take-total-control-of-your-networking-with-net-and-udp)

## Requirements

- UDP-only for simplicity (refer to Q3 architecture)
- Client interpolation
- Client input prediction and correction
- Security (UDP over SSH Tunnel?)
- Delete Hackers (Server does everything)
- Test suite: lag simulation, metric overlay, etc.

## Terminology

Two-way serializable:

- `Notification`: deliver a message (debugging, for example), but does not cause in-game effects

Server-to-client serializables:

- `GameState`: continuous payload that carries gameplay states (e.g. creature position, animationState)
- `Command`: one-time payload, and cause some in-game effects
  - WorldCommand (e.g. door opening, ambient visual effect application)
  - InterruptCommand (e.g. playMovie, startDialog)
  - ContextualCommand (e.g. animated damage text)

Client-to-server serializable:

- `Event`: movement, interactions
  - Movement Event
  - Interact Event
  - Shoot/QueueActionEvent

## Architecture

### Data Structure Samples

Server to Client Objects:

```c++
struct GameState {
    uint32_t objId;
    uint32_t timestamp; // for interpolation

    glm::vec3 position;
    float heading;

    // ... args
};

struct Command {
    bool ack = false;

    uint8_t type;

    // ... args
};

struct CommandWorld : public Command {};
struct CommandInterrupt : public Command {};
struct CommandContextual : public Command {};
```

Client to Server Objects:

```c++
struct Event {
    bool ack = false;

    uint8_t type;
    uint32_t timestamp; // for lag compensation

    // ... args
};

struct EventMovement : public Event {};
struct EventInteract : public Event {};
```

Interpolation Data Structure: history of `GameState`s.
This is very rudimentary, it may be better to make a subclass of SpatialObject.

```c++
class GameStateHistory {
public:
    /** interpolate or extrapolate */
    glm::vec3 getPosition(uint32_t id);

    /** interpolate or extrapolate */
    glm::vec3 getHeading(uint32_t id);

private:
    /** maps objId to its history of GameState */
    std::map<uint32_t, std::list<GameState>>;
};
```

**Socket Buffer Workers**: use threadpool or (queue + multiple worker threads)

### Client Architecture

Client Game Loop:

- Client-side prediction (movement, shoot, etc.)
- Push events asynchronously, e.g. `pushEvent(e, ack=False)`
- Interpolate NPC/creature locations and/or animation states
- Render

Client receive buffer workers:

- Update `GameState`; decide  correction
- Handle `Command`, apply effects

### Server Architecture

Server Game Loop:

- Same logic as single-player game loop
- Lag compensation (maybe not applicable for OG base game, but keep this in mind for the future)
- Render

Server transmit buffer workers:

- Broadcast `GameState`, by default 10 times per second.
  - Use delta compression to minimize traffic
  - Only worry about moveable objects in render-range, otherwise there are simply too much traffic
  - If necessary, broadcast 10 `GameState`s at once by rotation
- Broadcast any `Command` as soon as they become available

Server receive buffer workers:

- Handle events from client, update positions/queue actions, etc.

## Scenario Testing

This section is dedicated to construct edge-case scenarios for multiplayer. Assuming reasonable lag for all players.

**Case 1**: consider player A and B, player A force jump to a monster.

Player A's POV:

- A clicks on the monster
- Client-side prediction: A instantly applies `EffectForceJump` from point X(A) to Y(monster) and is set to power attack animation
- Push `EventForceJump` to server
  - If packet is dropped or `delay > timeout`: with client-side correction, A teleports back to X and nothing happens.
  - If `delay <= timeout`: A stays at Y; after a laggy moment receives `CommandAnimatedText` and damage is applied to the monster

Player B's POV:

- A is moving erratically
- Server receives `EventForceJump` from A, and applies to `EffectForceJump`
- Server broadcasts `A`'s position and animation
- Since B's receive buffer worker continuously update A's `GameState`, the animation is interpolated to be power attack animation, and the velocity by interpolation is the dashing velocity, so A is doing a near-perfect force jump.

**Case 2**: consider player A and B, A is queued to attack monster, and then press movement key while navigating to interrupt.
Player A's POV:

- A clicks on the monster
- Client-side prediction: attack icon shows up in action queue, nothing happens yet
- Push `EventQueueAction` to server
  - If packet is dropped or `delay > timeout`: with client-side correction, A's `actionQueue` is reset on client
  - If `delay <= timeout`: server starts `navigateCreature(A)` and A sees itself moving.
- A pressed movement buttons
- Client-side prediction: A moves immediately and correctly
- Push `EventMovement` to server
- Server lag compensation checks the timestamp that it receives A's input, use interpolation to find A's position at that time, and apply the movement
- If packet is dropped, client-side correction applies (preferably a smooth correction) 

**Case 3**: consider player A and B, A initiates a duel with a monster.
Player A's POV:

- A click the monster to attack, `EventQueueAction` is received by server
- Server sees that both A and monster are attacking each other, and register a duel and set dueling animation state for A and monster
- Server broadcasts `GameState`
- A sees dueling animation play out

## Game State Construction

| Class           | Relevant Fields                                        |
| --------------- | ------------------------------------------------------ |
| `SpatialObject` | `position`, `heading`                                  |
| `Creature`      | `position`, `heading`, `animState`, `HP`, `equipments` |
