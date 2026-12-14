# ChessLab

Standalone Android chessboard and position analyzer. Supports legal move entry, FEN/PGN import and export, undo, board flip, and a lightweight candidate-move search. It does not connect to Chess.com or provide assistance inside live rated games.

## Build

Pushes to `main` trigger the GitHub Actions workflow. The debug APK is uploaded as the `ChessLab-debug-apk` workflow artifact.

Build workflow uses the runner-provided Android SDK command-line tools.

The Android CI pipeline now installs only supported SDK packages.
