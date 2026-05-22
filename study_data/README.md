# Study data
This is the data generated for the final study. Settings used detailed below:

The same JSON is used for both (seed of 1). The generated data uses normal distribution and is created via ContextFreeGrammar.
privacy.resistFingerprinting is set to false in Firefox about:config to enable more precise timing measurements.

There's four different sets: 
- 100 elements, 1x1000 runs
- 500 elements, 1x1000 runs
- 1000 elements, 2x500 runs
- 1500 elements, 4x250 runs

Set 100 and 500 is run 2 times (once for each language) on Firefox (Gecko) comparing Rust/JS.
Set 1000 is run 4 times (twice for each language) on Firefox (Gecko) comparing Rust/JS.
Set 1500 is run 8 times (four times for each language) on Firefox (Gecko) comparing Rust/JS.

The reason the bigger sets are divided into multiple smaller runs is because the program otherwise becomes unstable and crashes after about 700 runs. This also negatively affected the performance measured with latter runs taking increasingly longer.

Each set is performed on a fresh incognito window. This makes sure that no caching between sets happen while giving time for
interpreter optimization.

All tests have been performed on the same machine during similar circumstances to ensure results are as fair as possible.

