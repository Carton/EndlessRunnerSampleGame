# Endless Runner Refactor

Unity's endless runner game sample "Trash Dash" refactored.

This project is based on https://github.com/JoanStinson/EndlessRunnerRefactor and made a few changes:

✅ Fix FPS limitation by changing `Application.targetFrameRate = 60;` to `Application.targetFrameRate = 300;` in [MusicPlayer.cs](Assets/Scripts/Sounds/MusicPlayer.cs)<br>
✅ Project set to be opened by latest Unity version (2022.3.62f3)<br>

# System Performance Test Related

- If you want a shrunken APK size that only keeps the start scene (currently ~45 MB instead of the original ~95 MB), check out the `perf_test` branch.
- Check out the `mock_top_games` branch to mock some top games.
