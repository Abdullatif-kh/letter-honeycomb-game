<div align="center">

# Letter Honeycomb

**A two-team quiz game played on a honeycomb board, inspired by the Arabic TV show "Huroof".**

Arabic and English letters, light and dark themes, and it runs in any browser.

[**Play online**](https://abdullatif-kh.github.io/letter-honeycomb-game/)

<img src="docs/screenshots/01-board.png" alt="The honeycomb board" width="100%">

</div>

## How to play

1. The quiz master picks a letter with the random letter button.
2. The quiz master asks a question whose answer starts with that letter.
3. The first team to ring the bell gets the first chance to answer. A correct answer turns the cell into the team's color. A wrong answer passes the question to the other team.
4. The team that wins a cell picks the next letter.

| Team | Goal |
|---|---|
| Red | Connect a vertical line across the board |
| Green | Connect a horizontal line across the board |

Teams get 3 seconds to answer first and 10 seconds when the question passes to them. A match is the best of three rounds.

## Features

- Arabic and English letter sets
- Click a cell to mark it for a team, with a random letter picker
- Shuffle the letters or reset the board between rounds
- Zoom controls to resize the board
- Light and dark themes
- Responsive layout that works on phones and tablets
- Game state is saved in the browser, so a refresh will not lose your match
- No installation and no dependencies

## Run it locally

```bash
git clone https://github.com/Abdullatif-kh/letter-honeycomb-game.git
cd letter-honeycomb-game
```

Then open `index.html` in a browser.

## Project layout

```
├── index.html    Page structure
├── script.js     Board logic, themes and language
└── styles.css    Styling
```

Plain HTML, CSS and JavaScript.

## Credits

Inspired by the TV show "Huroof". This is an independent fan project and is not affiliated with the show.

Built by [Abdullatif Alkhanbashi](https://github.com/Abdullatif-kh).
