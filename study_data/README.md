# Study data
This is the data generated for the final study. Settings used detailed below:

The same JSON is used for both (seed of 1). The generated data uses normal distribution and is created via ContextFreeGrammar.
privacy.resistFingerprinting is set to false in Firefox about:config to enable more precise timing measurements. The data appear to not be as exact as Chrome however, in which I did not find a similar setting.

There's four different sets: 
- 100 elements, 1x1000 runs
- 500 elements, 1x1000 runs
- 1000 elements, 2x500 runs
- 1500 elements, 4x250 runs

Set 100 and 500 is run 4 times, 2 times on Firefox (Gecko) comparing Rust/JS and 2 times on Chrome (V8) comparing Rust/JS.
Set 1000 is run 8 times, 4 times on Firefox (Gecko) comparing Rust/JS and 4 times on Chrome (V8) comparing Rust/JS.
Set 1500 is run 16 times, 8 times on Firefox (Gecko) comparing Rust/JS and 8 times on Chrome (V8) comparing Rust/JS.

The reason the bigger sets are divided into multiple smaller runs is because the program otherwise becomes unstable and crashes after about 700 runs. This also negatively affected the performance measured with latter runs taking increasingly longer.

Each set is performed on a fresh incognito window. This makes sure that no caching between sets happen while giving time for
interpreter optimization.

All tests have been performed on the same machine during similar cirumstances to make the result as fair as possible.

