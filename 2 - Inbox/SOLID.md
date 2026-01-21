---
noteID: 0086a71c-593e-40d3-a671-7b3fd9aa179e
---
Imagine you are building a 2d platformer game. The game has multiple enemies.
You have just started learning Object Oriented principles. 
The game is to have various animals but when you start developing the game you don't have the whole idea 
Your brother who is a senior developer is there to help you.

```typescript
enum Action {
  walk,
  run,
}

class Animal {
  name: string;

  public constructor(name: string) {
    this.name = name;
  }

  public doAction(action: Action) {
    switch (action) {
      case Action.run:
        if (this.name === "elephant") {
          console.log(`${this.name} is running. but slow and with great power`);
        } else if (this.name === "tiger") {
          console.log(
            `${this.name} is running. fast but losing stamina rapidly`
          );
        } else if (this.name === "tortoise") {
          console.log(`${this.name} is running. 😂 are you kidding!!`);
        }else{
            console.log(`${this.name} doesn't know how to run`)
        }
        break;
      case Action.walk:
        if (this.name === "elephant") {
          console.log(`${this.name} is walking. slowly and calmly`);
        } else if (this.name === "tiger") {
          console.log(
            `${this.name} is walking. keenly looking for a prey`
          );
        } else if (this.name === "tortoise") {
          console.log(`${this.name} is walking. this is what he is best at doing!!`);
        } else{
            console.log(`${this.name} doesn't know how to walk`)
        }
        break;
      default:
    }
  }
}

const elephant = new Animal("elephant")
elephant.doAction(Action.walk)


const tiger = new Animal("tiger")
tiger.doAction(Action.run)



/**
Problems : 
1. Does not follow single responsibility principle
2. Open-closed principle is violated as well
*/

```


Good start. 
Atleast you have taken the first step towards building your dream project.
But the function `doAction` will become very cluttered on adding more functionality and animals.
Moreover `doAction` is handed too many responsibility which is not a good thing.
 Lets implement Single Responsibility Principle or kind of SRP

```ts
class Animal {
  name: string;

  public constructor(name: string) {
    this.name = name;
  }

  public walk() {
    if (this.name === "elephant") {
      console.log(`${this.name} is walking. slowly and calmly`);
    } else if (this.name === "tiger") {
      console.log(`${this.name} is walking. keenly looking for a prey`);
    } else if (this.name === "tortoise") {
      console.log(
        `${this.name} is walking. this is what he is best at doing!!`
      );
    } else {
      console.log(`${this.name} doesn't know how to walk`);
    }
  }

  public run() {
    if (this.name === "elephant") {
      console.log(`${this.name} is running. but slow and with great power`);
    } else if (this.name === "tiger") {
      console.log(`${this.name} is running. fast but losing stamina rapidly`);
    } else if (this.name === "tortoise") {
      console.log(`${this.name} is running. 😂 are you kidding!!`);
    } else {
      console.log(`${this.name} doesn't know how to run`);
    }
  }
}


/*
Some what satisfies SRP and open closed principle 
but not to the full extent
*/

```


Now that we have created functions for each action they kind of follow SRP but still there are some issues.
If more animals are added then these functions have to be modified . This violates open-closed principle.

## Open closed principle

```ts
abstract class Animal {
  name: string;

  constructor(name: string) {
    this.name = name;
  }

  public abstract run();
  public abstract walk();

  // adding new method
  public abstract swim();
}

class Elephant extends Animal {
  constructor() {
    super("elephant");
  }
  public run() {
    console.log(`${this.name} is running. but slow and with great power`);
  }
  public walk() {
    console.log(`${this.name} is walking. slowly and calmly`);
  }

  public swim() {
    throw Error(`${this.name} cannot swim`);
    // OR
    // return
  }

  // violates liskov's substitution principle
  // not all the animals have a kick power which can be considered a feature
  public kick() {
    console.log(`${this.name} kicks very bad`);
  }
}

class Tiger extends Animal {
  constructor() {
    super("tiger");
  }
  public run() {
    console.log(`${this.name} is running. fast but losing stamina rapidly`);
  }
  public walk() {
    console.log(`${this.name} is walking. keenly looking for a prey`);
  }

  public swim() {
    console.log(`${this.name} is swimming. But its very basic`);
  }
}

class Eagle extends Animal {
  constructor() {
    super("eagle");
  }
  public run() {
    console.log(
      `${this.name} is running. Running you say, its not made for that`
    );
  }
  public walk() {
    console.log(`${this.name} is walking.`);
  }

  public swim() {
    throw new Error(`${this.name} cannot swim`);
  }

  // violates Liskov substitution
  public fly() {
    console.log(`${this.name} flies, very high in the sky`);
  }
}

class Sparrow extends Animal {
  constructor() {
    super("sparrow");
  }
  public run() {
    console.log(`${this.name} is running. or you can hopping.`);
  }
  public walk() {
    console.log(`${this.name} is walking.`);
  }

  public swim() {
    throw new Error(`${this.name} cannot swim`);
  }

  // violates Liskov substitution
  public flyLow() {
    console.log(`${this.name} flies, NOT very high in the sky`);
  }
}
const ele = new Elephant();
ele.run();

const tig = new Tiger();
tig.walk();

function flyAnimal(bird: Eagle) {
  bird.fly();
}

flyAnimal(new Eagle()); // works
flyAnimal(new Sparrow());
//

```



## Liskov's Substitution Principle

```ts
{
  name: string;

  constructor(name: string) {
    this.name = name;
  }
}

interface Walkable {
  walk: () => void;
}

interface Runnable {
  run: () => void;
}

interface Flyable {
  fly: () => void;
}

interface Kickable {
  kick: () => void;
}

class Elephant extends Animal implements Walkable, Runnable, Kickable {
  constructor() {
    super("elephant");
  }

  public walk() {
    console.log(`${this.name} is walking. slowly and calmly`);
  }
  public run() {
    console.log(`${this.name} is running. but slow and with great power`);
  }
  public kick() {
    console.log(`${this.name} kicks very bad`);
  }
}

class Tiger extends Animal implements Walkable, Runnable {
  constructor() {
    super("tiger");
  }

  public walk() {
    console.log(`${this.name} is walking. keenly looking for a prey`);
  }
  public run() {
    console.log(`${this.name} is running. fast but losing stamina rapidly`);
  }
}

class Eagle extends Animal implements Walkable, Runnable, Flyable {
  constructor() {
    super("eagle");
  }

  public walk() {
    console.log(`${this.name} is walking.`);
  }
  public run() {
    console.log(
      `${this.name} is running. Running you say, its not made for that`
    );
  }
  public fly() {
    console.log(`${this.name} flies, very high in the sky`);
  }
}

class Sparrow extends Animal implements Walkable, Runnable, Flyable {
  constructor() {
    super("sparrow");
  }

  public run() {
    console.log(`${this.name} is running. or you can hopping.`);
  }
  public walk() {
    console.log(`${this.name} is walking.`);
  }

  // violates Liskov substitution
  public fly() {
    console.log(`${this.name} flies, NOT very high in the sky`);
  }
}



```


## Interface Segregation


## Dependency Inversion

```ts

class Animal {
  name: string;

  constructor(name: string) {
    this.name = name;
  }
}

interface Runnable {
  run: () => void;
}

class Runnable_speed implements Runnable {
  run() {
    console.log(`runing very speed`);
  }
}

class Runnable_slow implements Runnable {
  run() {
    console.log(`runing slow, very slow`);
  }
}

class Elepant extends Animal implements Runnable{
    rb : Runnable;

    constructor(rb : Runnable){
        super("elephant")
        this.rb = rb
    }

    run(){
        this.rb.run()
    }
}

class Cheetah extends Animal implements Runnable{
    rb : Runnable
    constructor(rb : Runnable){
        super("cheetah")
        this.rb = rb
    }

    run(){
        this.rb.run()
    }
}

const elepant = new Elepant(new Runnable_slow())
const cheetah = new Cheetah(new Runnable_speed())


const runningAnimals : Runnable[] = [elepant,cheetah]

for(const animal of runningAnimals){
    animal.run()
}

```


