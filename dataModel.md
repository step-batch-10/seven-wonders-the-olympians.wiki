
```ts
enum Age {
  I = 1,
  II = 2,
  III = 3,
}

enum Resource {
  Wood,
  Stone,
  Clay,
  Ore,
  Glass,
  Papyrus,
  Textile,
}

enum CardColor {
  Brown,
  Grey,
  Blue,
  Green,
  Red,
  Yellow,
  Purple,
}

enum Direction {
  Left = "Left",
  Right = "Right",
}

enum StageStatus {
  Unbuilt,
  Built,
}

enum CardEffectType {
  Resource,
  VictoryPoints,
  Shields,
  Coin,
  TradeDiscount
}

enum ActionType {
  Build ,
  Wonder ,
  Discard ,
}

interface CardEffect {
  type: CardEffectType;
  value: Resource[];
  // futureUse categories remaining 
}

interface Card {
  id: number;
  name: string;
  age: Age;
  color: CardColor;
  cost: number | Resource[];
  effects: CardEffect[];
}

interface Room {
  id: number;
  players: Player[];
  numOfPlayers: number;
  game: Game;
}

interface Stage {
  stageNumber: number;
  cost: Resource[];
  status: StageStatus;
}

interface Wonder {
  name: string;
}

interface Player {
  id: number;
  name: string;
  wonder: Wonder;
  hand: Card[];
  board: Card[];
  coins: number;
  militaryPoints: number;
  discarded: Card[];
  stageProgress: Stage[];
  addPlayer(id:number,name:string,wonder:Wonder)
}

interface Game {
  id: number;
  players: Player[];
  age: Age;
  deck: Card[];
  currentTurn: Player;
  addGame(id:number,players:Player[]):void
}