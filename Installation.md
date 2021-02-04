- Install the Python module:
  - With `PIP`:
    - Stable: `python -m pip install discordsdk`
    - Latest/Development: `python -m pip install git+https://github.com/LennyPhoenix/py-discord-sdk.git`
  - With `setup.py` (latest):
    - `git clone https://github.com/LennyPhoenix/py-discord-sdk.git`
    - `cd py-discord-sdk`
    - `python -m setup install`

- Download [Discord Game SDK (2.5.6)](https://dl-game-sdk.discordapp.net/2.5.6/discord_game_sdk.zip).

- Grab the shared libaries from `discord_game_sdk.zip`'s `lib` directory and place them in your project's own `lib` directory:

  ![Shared libraries in the lib directory](static/libraries.png)

- The library is ready to use, just `import discordsdk` to get started!

  Head over to the [`examples/`](https://github.com/LennyPhoenix/py-discord-sdk/tree/master/examples) directory for some example code.
