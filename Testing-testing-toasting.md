**WARNING**: I'm doing my best on keeping gnomy's code robust, which includes testing as much as possible. Keep in mind that I'm fairly new to the whole automated testing world, so the tests I have written so far might be far from perfect, including the possibility of writing redundant things.

Activities, Fragments and ViewModels should be as free as possible from complex code, having to perform only the necessary (and in many cases, long) manipulation of visual elements in the case of Activities and Fragments, and mostly setters/getters in the case of ViewModels.

This means that heavy logic, especially if it isn't dependant on android components, must be moved to the `util` package, grouping related tasks (static methods) in a single class. These classes then must be tested as regular jUnit tests.

As for code that depends on android components (and that is, most of the time, related to UI interaction), still try to isolate logic inside methods of the specific Activity/Fragment/class. The project uses espresso with the help of mockito to perform instrumentation tests to cover both UI interactions and custom database manipulation (as it depends on androidx package).

Currently, only unit tests are automatically performed for pull requests, but if anyone can find a way to make Travis check instrumentation tests too, that would be awesome.