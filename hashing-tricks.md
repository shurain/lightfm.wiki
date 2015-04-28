# Hashing Tricks

Current implementation of LightFM support rudimentary hashing tricks. Instead of mapping all weights into the same space, LightFM separates `w` weights and `v` weights. Since we almost always interact with `v_if`s with varying `f`s in a sequential manner, it is better, performance-wise, to keep them together rather than hashing and scattering them.



## Reference

- Kilian Weinberger; Anirban Dasgupta; John Langford; Alex Smola; Josh Attenberg (2009). Feature Hashing for Large Scale Multitask Learning (ICML)