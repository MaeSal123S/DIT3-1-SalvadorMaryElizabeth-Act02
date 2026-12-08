# MultiHello

## Reflection
*What did you observe about the app lifecycle when switching between screens or minimizing the app?*
When I went to Screen 2, Screen 1 was paused first, then Screen 2 went through onCreate, onStart, and onResume, and only after that did Screen 1 stop. Going back brought Screen 1 back through onRestart, while Screen 2 was destroyed. When I minimized the app, it called onPause and onStop, and when I opened it again, it ran onRestart, onStart, and onResume.

*What did you learn about activity management in Android?*
I learned that Android uses lifecycle methods to handle the state of each activity. Moving between activities is done with Intents, and each lifecycle method has its own role, such as setting up, pausing, saving data, or freeing resources.