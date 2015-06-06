Configuration for `think` is stored in `~/.config/think.conf` (or wherever your `XDG_CONFIG_HOME` is):

```ini
[Think]
command = play
file = /home/kwpolska/Dropbox/Media/Wielka Gra.mp3
behavior = wait
```

* `command` is the command of the player that will be executed.  You can use
  `play` (from `sox`) or any other fast CLI music player.
* `file` is the filename that will be given as the sole argument to the play command. No escaping is necessary. See the [[Music]] page for some hints.
* `behavior` can be one of:

  * `return` — return control to the terminal as soon as the program finishes, without stopping the music
  * `wait` — wait until music stops before returning control
  * `stop` — stop the music and return control immediately