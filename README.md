# 2D MOBA Game — Java / libGDX

A playable single-player MOBA-inspired 2D game built in Java using the libGDX framework.
Developed as a second-semester OOP project at NUST by a team of 4.

> This fork is my personal continuation of the project. Currently refactoring
> the codebase from traditional OOP to an Entity-Component-System (ECS)
> architecture for improved modularity and scalability.

---

## What It Is

A top-down MOBA-style game where the player controls a hero unit against
rule-based bot opponents. The game features lane-based combat, tower defense
mechanics, and animated characters — all built from scratch using libGDX.

---

## My Contributions (Original Team Repo)

I was the team lead for this project and served as the integration point
across all four subteams. My specific work:

**Animation System**
- Expanded the animation management system built on `TextureAtlas` and
  `AssetManager` — a teammate laid the initial foundation, I built on top of it
- Extended the HashMap-based texture caching so assets load once at startup
  and are reused across all entities at runtime
- Implemented state-driven animation transitions (idle, walk, attack, death)
  for every character in the game

**Tower & Game Logic**
- Co-designed the tower subsystem with a teammate: state machine, attack logic,
  and priority-based target selection — neither of us could have done this part alone
- Acted as the go-between across subteams, understanding both ends of the codebase
  well enough to help with integration decisions

**Bug Fixes**
- Handled most of the bug fixing pass at the end of the project

---

## Tech Stack

Java · libGDX · Tiled (map editor) · TexturePacker · Gradle

---

## Running the Project

Requires Java 21+

```bash
git clone https://github.com/Shaheer-Pk/2D-Dota2
cd 2D-Dota2
./gradlew lwjgl3:run
```

You can also use `./gradlew run` as a shorthand.

---

## Original Team Repository

Full commit history and all contributors are on the
[original shared repository](https://github.com/sdlifhails9000/semester_2_OOP_project).

---

## Planned: ECS Refactor

The current architecture uses traditional OOP inheritance which creates tight
coupling between systems. This fork will progressively migrate to an
Entity-Component-System pattern to decouple game logic from rendering and
state management.
