# Websockets API

| Emmitter | Message        | Return | Comment                              |
| -------- | -------------- | ------ | ------------------------------------ |
| client   | preload config | Config | Load Configuration                   |
| client   | ready          | none   | tell user is ready to start the game |
| server   | start          | none   | start game                           |
| client   | input          | none   | Users keyboard inputs                |
| server   | positions      | none   | paddles and ball positions           |