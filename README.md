# Investigating Vue Vapor bundle size

This repo is testing the bundle size with Vue Vapor. Most of the analysis was done using rc.1 but the improvements in rc.2 are shown where relevant.

The table below shows the minified size of the output `.js` file built with different versions of Vue:

| Build            |  Size in kB |
|------------------|------------:|
| 3.5.40           |       65.52 |
| 3.6.0-rc.1       |       69.34 |
| 3.6.0-rc.1 Vapor |       75.98 |
| 3.6.0-rc.2 Vapor |       71.89 |

The Vapor interop plugin is not being used in any of the builds.

All sizes in this analysis are based on minified builds without compression. Compression makes all the numbers smaller but the gist remains the same.

## 3.6.0-rc.1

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
| `TransitionGroup` |     21.5 |

With a VDOM build, these features only add about 1 kB each, apart from `TransitionGroup`, which adds about 7.6 kB.

There is some overlap and shared code between these features, so the total combined size is less than the table suggests, but once all these features are included it adds up to give a bigger bundle than the VDOM build.

## 3.6.0-rc.2

The rc.2 release has some size improvements for `TransitionGroup`:

| Feature           | Extra kB |
|-------------------|---------:|
| `TransitionGroup` |     12.7 |

That's an improvement of about 8.8 kB from rc.1.

Some of those gains are lost once other features are included. The overall size of the Vapor build for the code in this repo has dropped from 75.98 kB to 71.89 kB, a saving of 4.09 kB. The DOM build is essentially unchanged at 69.37 kB.

## 3.5.40

Building with 3.5.40 yields a `.js` file of 65.52 kB. It's no great surprise that 3.6.0 is bigger, that's normal for minor releases, but it seems likely that many real users will be upgrading straight from 3.5 to 3.6 Vapor and will be hoping to see a bundle size improvement.
