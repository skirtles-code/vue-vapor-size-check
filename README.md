# Investigating Vue Vapor bundle size

This repo is using Vue 3.6.0-rc.1 to test the bundle size with Vue Vapor.

The code is using Vapor mode without the interop plugin.

Building the application yields a `.js` file of 75.98 kB.

To build without Vapor, remove the `vapor` attributes from the 2 components and switch `createVaporApp` to `createApp`. That yields a `.js` file of 69.34 kB.

So the Vapor build is roughly 6.6 kB **bigger** than the VDOM build.

The Vite configuration has `__VUE_OPTIONS_API__: false`. That doesn't make much difference to a Vapor build, but it does significantly reduce the size of the VDOM build. Without that setting, the size is 75.02 kB. That's still slightly smaller than the Vapor build. But if an application can use Vapor mode then it can also use `__VUE_OPTIONS_API__: false`, so it seems fair to keep that setting when making comparisons.

So why is the Vapor mode build bigger?

For a really minimal 'Hello world' application, Vapor mode yields a much smaller build than the VDOM equivalent. It's roughly 15 kB smaller. But that isn't very realistic and a lot of the Vapor mode functionality is tree-shaken.

The table below gives a rough estimate for how much each feature adds to a Vapor mode build:

| Feature           | Extra kB |
|-------------------|---------:|
| `defineModel`     |      4.1 |
| `<slot>`          |      9.5 |
| `v-bind` in CSS   |      4.2 |
| `v-if`            |      2.5 |
| `v-for`           |      5.1 |
| `TransitionGroup` |     25.6 |

With a VDOM build, these features only add about 1 kB each, apart from `TransitionGroup`, which adds about 7.9 kB.

There is some overlap and shared code between these features, so the total combined size is less than the table suggests, but once all these features are included it adds up to give a bigger bundle than the VDOM build.

The sizes given above are based on minified builds without compression. Compression makes all the numbers smaller but the gist remains the same.