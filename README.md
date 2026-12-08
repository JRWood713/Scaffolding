# Scaffolding!

A two-player Brooklyn board game, playable in the browser.

The **Kids** race to climb the scaffolding to the roof. The **Grumpy Neighbor** races to get the cop car to "Cops Arrive!" First one there wins.

**Play:** https://jrwood713.github.io/Scaffolding/

## Modes
- **Play on two devices**: each player on their own phone or computer. The host gets a 4-letter code and a link to send. The devices connect directly (WebRTC via PeerJS), and the host's page runs the game, so keep it open.
- **Play the computer**: pick the Kids or the Neighbor and a search bot plays the other side. At each decision it tries every legal play, plays each one forward many times on copies of the game with the hidden cards reshuffled (it never sees your hand), and picks the one that wins most often. Its smaller choices, like where to put a tile, follow simple built-in rules.
- **Pass-and-play**: one device, hands hidden between turns.
- **Open hands**: one device, both hands visible, for practice.

The full rules are in the game under **Rules**, and the complete written rules and card list (current version: v5) are in [RULES.md](RULES.md).
