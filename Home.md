# Command implementation roadmap

EX commands

| Command           | Action                 | Status            | Notes             |
| -------------     | -------------          | -------------     | -------------     |
| :q                | Quit                   | Implemented       |                   |
| :q!               | Quit without saving    | Implemented       |                   |
| :s                | Save                   | Implemented       | Only in aretext   |
| :w                | Save                   | Implemented       |                   |
| :q                | Quit                   | Implemented       |                   |
| :sq               | Save and Quit          | Implemented       | Only in aretext   |
| :wq               | Save and Quit          | Implemented       |                   |
| :s!               | Force save             | Implemented       | Only in aretext   |
| :w!               | Force save             | Implemented       |                   |
| :sq!              | Force Save and Quit    | Implemented       | Only in aretext   |
| :wq!              | Force Save and Quit    | Implemented       |                   |
| :r!               | Force reload           | Implemented       | Only in aretext   |
| :f                | Find and open          | Implemented       |                   |
| :p                | Open previous document | Implemented       | Only in aretext   |
| :n                | Open next document     | Implemented       | Only in aretext   |
| :ta               | Toggle show tabs       | Implemented       | Only in aretext   |
| :te               | Toggle tab expand      | Implemented       | Only in aretext   |
| :nu               | Toggle line numbers    | Implemented       | Only in aretext   |
| :ai               | Toggle auto-indent     | Implemented       | Only in aretext   |
| :m                | Start/stop recording macro | Implemented   | Only in aretext   |
| :r                | Replay macro           | Implemented       | Only in aretext   |