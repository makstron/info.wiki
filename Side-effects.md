## Side-effects

* LaunchedEffect - run suspend functions in the scope of a composable
* rememberCoroutineScope -  obtain a composition-aware scope to launch a coroutine outside a composable
* rememberUpdatedState - reference a value in an effect that shouldn't restart if the value changes
* DisposableEffect - effects that require cleanup
* SideEffect - publish Compose state to non-Compose code
* produceState - convert non-Compose state into Compose state
* derivedStateOf - convert one or multiple state objects into another state (save some computation until parameters for computation the same)
* snapshotFlow - convert Compose's State into Flows

https://www.youtube.com/watch?v=gxWcfz3V2QE&ab_channel=PhilippLackner 

https://developer.android.com/jetpack/compose/side-effects