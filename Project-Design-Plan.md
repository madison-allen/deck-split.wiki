# Project Design Plan (WIP)
1. V1 Features
   - A timer that can be started and stopped
   - Splits that can save times when triggered
   - A menu that can add splits to runs
   - Hotkeys than can be configured to start/stop the timer and trigger a split
   - An overlay that lets you see your current time/split
      - This should be configurable to hide/display overlay with hotkey
      - Could potentially be in the footer or header of the screen (if that is possible in-game)
      - This could be a late V1 feature or V2 feature. The current focus is to get the overall system working.
   - Toast notifications for split times
      - Until the overlay is implemented, this will be the only way to monitor splits during a run.
      - Can be enabled/disabled
      - Cannot be enabled while split overlay is enabled
   - Storage for runs
      - Store an entry for each game
         - Store the personal best run
         - Store the personal best for each split/segment
2. Potential V2 Features
   - Auto splitter support
   - Split importing/exporting support