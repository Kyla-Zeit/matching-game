# Matching Game

A timed animal matching game built with C# and WPF. Sixteen animal emoji are dealt face up in a 4x4 grid; click two matching animals to clear the pair, and clear all eight pairs as fast as you can. The elapsed time runs at the bottom of the window, and when you finish, clicking the time text deals a new game.

This is a small learning project. The animals stay visible, so it is a speed-matching game rather than a memory game. There is no score history or difficulty setting.

## Build and run

This is a .NET Framework 4.8 project, so it builds and runs on Windows.

1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/) with the
   ".NET desktop development" workload.
2. Open `MatchGame\MatchGame.sln`.
3. Press F5 to build and run.

From a Developer PowerShell for Visual Studio, the equivalent commands are:

```powershell
msbuild MatchGame\MatchGame.sln /p:Configuration=Release
.\MatchGame\MatchGame\bin\Release\MatchGame.exe
```

## Project layout

- `MatchGame/MatchGame/MainWindow.xaml` - the grid layout.
- `MatchGame/MatchGame/MainWindow.xaml.cs` - dealing, matching, and the timer.
- `MatchGame/MatchGame/App.xaml.cs` - application entry point.
