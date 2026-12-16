# Brave Fox

A 2D jump-and-run game in object-oriented JavaScript, drawn on an HTML canvas. I built it on my own at the Developer Akademie.

Deep in the green forest lives a little fox who loves its duck friends. When the hunters come to catch them all, the brave fox throws the ducks to safety, right at the hunters, and chases them out of the forest.

**Play it live:** [johannesstuschka.at/brave-fox](https://johannesstuschka.at/brave-fox/)

## Features

- Collect ducks and berries, throw ducks at the hunters and defeat the big hunter boss at the end
- Walking and shooting hunters, plus a boss with its own health bar
- Status bars for health, ducks and berries
- Music and sound effects that you can switch off, fullscreen mode
- End screen with "You win!" or "Game over", the collected berries and a restart
- Touch buttons on phones and tablets

## Controls

| Key | Action |
| --- | --- |
| ← → | Walk |
| ↑ | Jump |
| D | Throw a duck |
| M | Sound on / off |
| Esc | Leave the game |

On phones and tablets, use the buttons on the screen.

## Tech

JavaScript with ES6 classes, HTML5 Canvas and CSS, no framework and no libraries. Every object in the game is its own class: the fox, the hunters, the boss, the bullets, the collectibles and the world that draws them.

## Run locally

1. Clone the repository.
2. Open `index.html` with a local web server, e.g. the Live Server extension in VS Code.
