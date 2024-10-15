# 1: INTRODUCTION

> Nothing to implement

# 2: THE CARDS
# 3: BUILDING A DECK

Your Star Trek CCG ~~game~~ <i>deck</i> consists of a <i>seed deck</i> of <i>up to</i> 30 cards, plus a <i>draw deck</i> of <i>at least</i> 30 cards. Your seed deck consists of the cards you play during the game setup, while your draw deck consists of the cards you will play during the main game. You may also use any number of <i>side decks</i>, if you include the doorways to open them in your seed deck.

> "Game deck" as a term is not used in the code. The term is never used meaningfully in the rules. The ST:CCG Gemp code has a SubDeck class that represents the various decks within the deck (draw deck, seed deck, side decks, etc.). Cards in a deck are assigned to a SubDeck through the deck builder interface. Valid deck contents are flushed out more in Rulebook 3.1 and 3.2.

> [TODO: Implement side decks](../issues/21)

### Borg Rule: Non-[Bor] Borg Cards in Your Deck (3.0.1)

> TODO: Borg rules not yet implemented

## Seed Deck (3.1)

Your seed deck contains the cards you will use <i>before</i> the first turn. Your seed deck will probably include Dilemmas and Facilities, and might include Artifacts, Doorways, and other cards that state they may be seeded. You may include as many copies of each card as you like, as long as the total size of your seed deck is <i>no larger</i> than 30 cards.

> Seed deck is represented by SubDeck.SEED_DECK. Maximum seed deck size is a format-specific parameter (see maximumSeedDeckSize in stccgformats.hjson). The size limit is enforced in GameFormat.validateDeck(). This is called by the deck builder interface whenever changes are made to the deck. It is also called by the hall when creating a new game or joining an existing table or tournament.

> RULES QUESTION: This item doesn't explicitly put limits on the types of cards you can include in a seed deck. Given that it is legal to mis-seed cards under a mission as a bluff, my guess is that any card is legal to include in the seed deck.

> TODO: May be helpful to add a warning in the deck builder interface when a card is included in the seed deck but can only be mis-seeded.

#### Exception: Dilemma Seed Limit

No more than two copies of any single card may be seeded under Missions during the seed phase.

> RULES QUESTION: This doesn't seem to be a true statement. You can seed them, but if two copies have already been encountered, subsequent ones will be declared mis-seeds.

> TODO: [MVP] Rules on declaring mis-seeds have not yet been implemented in the code

Alongside your seed deck, you <i>must</i> bring a mission pile, and you <i>may</i> bring a site pile. These are separate from the seed deck, and they do not count toward its 30-card limit. (You may not include Missions or Sites in your 30-card seed deck.)

> Mission pile is represented by SubDeck.MISSIONS. More specifics on its structure below in 3.1.1.

> TODO: Site pile not yet implemented

#### Clarifications: Unique Seed Cards (3.1.0.1)

A seed card marked as "unique", such as Dead End, may technically be seeded more than once, but — like all unique cards — only one copy may be in play at any given time. If a second copy of the same card played by the same player is encountered, earned, or activated while the first is still in play, the second copy is immediately discarded.

> TODO: Build this specific example as a test to make sure uniqueness rules cover it

#### Tip: A Typical Seed Deck (3.1.0.2)

> Nothing to implement

#### Open Rules: No Dilemma Seed Limit (3.1.0.3)

The Dilemma Seed Limit rule does not apply under Open Rules. Open-format decks may seed any number of copies of the same dilemma.

> TODO: Open rules not yet implemented

#### Tip: Sites Without a Nor (3.1.0.4)

> Nothing to implement

### Mission Pile (3.1.1)

Your mission pile must include exactly 6 missions. Each of your missions must be at a different location. For example, Study Rare Phenomenon and Attack at Rare Phenomenon have the same location ("Compression anomaly"). Therefore, you cannot use both in your deck.

#### Exception: Universal Missions

If a mission has the ❖ universal symbol, like Analyze Radiation, you may include multiple copies.

> Mission pile is represented by SubDeck.MISSIONS. Mission pile requirements are enforced in GameFormat.validateMissionsPile(), which is called as part of the deck validation process.

### Site Pile (3.1.2)

> TODO: Sites not yet implemented

## Draw Deck (3.2)

Your draw deck may be of any size, as long as it contains at least 30 cards. You may put any card in your draw deck, except Tactic, Tribble, Trouble, and Q-Icon cards. However, you should avoid cards that must be seeded rather than played, such as Dilemmas and Artifacts, since you will normally have no way of using them if stocked in your draw deck. You may include as many copies of each card as you like.

> Draw deck is represented by SubDeck.DRAW_DECK. Minimum draw deck size is a format-specific parameter (see minimumDrawDeckSize in stccgformats.hjson). The size limit is enforced in GameFormat.validateDeck(). This is called by the deck builder interface whenever changes are made to the deck. It is also called by the hall when creating a new game or joining an existing table or tournament.

#### Tip: There Is No Card Limit (3.2.0.1)

> Nothing to implement

## Side Decks (3.3)

#### Tip: Q's Tent & Dyson Sphere as Download Warehouses (3.3.0.1)

#### Clarification: Side Deck Draws & Plays (3.3.0.2)

> [TODO: Implement side decks](../issues/21)

# 4: THE SEED PHASES

The Star Trek CCG begins with four seed phases, in which players establish the universe, followed by the play phase, in which players take alternating turns until one player wins.

The seed phases use your seed deck to "set the stage" for your adventure. Don't confuse them with mere setup, though! Victory or defeat often hinges on decisions you make in the seed phases.

There are four seed phases that must occur in sequence: the doorway phase, mission phase, dilemma phase, and the facility phase. Doorways, Missions, Dilemmas, and Facilities must be seeded in the corresponding phase. Other cards that seed (like Establish Landing Protocols) must seed during the Facility Phase.

> The seed phases are defined by their GameProcess classes - ST1EDoorwaySeedPhaseProcess, ST1EMissionSeedPhaseProcess, etc. Cards to be seeded are placed in the player's hand. Strictly speaking this isn't their "hand" according to the rules, but since the "hand" doesn't exist until the play phase, there should be no conflicts here.

> TODO: Dilemma seed phase not yet implemented

> TODO: Cards that seed in different phases than allowed by the rules (Beware of Q, Spacedoor, The Search for Spares)

Seed a card by placing it face-up on the spaceline or table; it is now in play. However, cards seeded under a mission, and any card with a [HA] Hidden Agenda icon, always seed face-down. Face-down cards are not considered "in play" until encountered or activated. You do not have to announce the title of cards seeded face-down, but your opponent may count them, or require you to announce how many face-down cards you have seeded, whenever he or she chooses.

> TODO: Confirm that cards are appropriately considered "in play"

A card with the Alternate Universe icon may only be seeded if a card (such as Alternate Universe Door) expressly allows you to seed AU cards.

> TODO: Implement AU icon rules

Determine by any mutually agreeable method (often a coin toss) which player will be the starting player. The starting player will go first in each of the seed phases, and will have the first turn of the play phase. Then, shuffle any side decks you have and proceed to the first seed phase. The game has now begun.

> The first player is determined automatically during ST1EPlayerOrderProcess.

#### Tip: [AU] Cards (4.0.1)
#### Clarification: Seed Phase Actions (4.0.2)
## Doorway Phase (4.1)
#### Open Rules: Alternating Seeds (4.1.0.1)
## Mission Phase (4.2)
#### Exception: Universal Missions May Multiply
#### Clarifications: Ambiguities - Regions (4.2.0.1)
#### Clarifications: Built-In Cards ("Mission II") (4.2.0.2)
#### Clarifications: Shared Missions are Both Players' (4.2.0.3)
## Dilemma Phase (4.3)
#### Tip: Hurt Opponent, Help Yourself (4.3.0.1)
#### Tip: Strategic Mis-seeds (4.3.0.2)
#### Open Rules: Alternating, Again (4.3.0.3)
## Facility Phase (4.4)
#### Tip: Facilities are in Space by Default
#### Clarifications: "Seed one (if playing)" (4.4.0.1)
#### Tip: "Outposts" (4.4.0.2)
#### Tip: Be Careful with Homeworlds (4.4.0.3)
### Seeding Sites (4.4.1)
### Starting the Game (4.4.2)

# 5: THE PLAY PHASE
# 6: PLAYING A CARD
# 7: EXECUTING ORDERS
# 8: END OF TURN
# 9: WINNING THE GAME
# 10: LIFE IN SPACE
# 11: STRANGE ENCOUNTERS
# 12: MISCELLANEOUS RULES