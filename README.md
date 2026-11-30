# Hi, I'm Koushik

Founding Engineer at Insurge AI; before that, a software engineering intern at Salesforce
(return offer). IIT Kharagpur '27. I work on backend systems and AI evaluation, and I like
understanding how things actually work, one layer deeper than I need to.

My work at both companies is private. Public work:

- **[RaftKV](https://github.com/dnathkoushik/raftkv)**: a Raft-replicated key-value store in
  C++20. A deterministic simulator injects faults (drops, partitions, crashes) and checks
  every run for safety and linearizability. A mutation suite plants eight known Raft bugs,
  and the tests catch all of them.
- **[Limit-Order-Book](https://github.com/dnathkoushik/Limit-Order-Book)**: performance work
  on a fork of a C++ matching engine. Object pools and an open-addressing hash map give +17 %
  throughput and cut p50 latency from 80 to 50 ns on a pinned Linux benchmark. A
  differential test against upstream runs in CI under ASan and UBSan.
- **[pcm-panel-pipeline](https://github.com/dnathkoushik/pcm-panel-pipeline)**: an end-to-end
  CFD pipeline (parametric CAD, meshing, then OpenFOAM with my own C++ solver plugins, then
  post-processing). CI runs the solver and checks the results against physical bounds.
- **[metro-navigator](https://github.com/dnathkoushik/metro-navigator)**: route planning on
  six Indian metro networks (Express, MongoDB). It runs BFS, and Dijkstra over
  (station, line) states, checked against brute force on every station pair.

Competitive programming: LeetCode Guardian (2300+) · Codeforces Expert (1800+)

[Portfolio](https://dnathkoushik.github.io) · [LinkedIn](https://www.linkedin.com/in/dnathkoushik/) · [Email](mailto:koushikcomhere@gmail.com)
