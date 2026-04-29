## 2024-04-29 - Optimize file reading in projectAnalyzer
**Learning:** Sequential await fs.readFile across the whole project causes a huge bottleneck.
**Action:** Replaced it with Promise.all batched mapping, limiting max concurrency to 50 items so we don't hit the OS' EMFILE limitation.
