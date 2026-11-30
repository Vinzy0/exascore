# ExaScore

<img src="docs/banner.svg" width="100%" alt="ExaScore grades and ranks synthetic exams, then splits the same work across parallel workers and merges one ranking.">

ExaScore grades and ranks synthetic student exams and benchmarks sequential versus parallel processing.

I built the Python benchmark and the local web demo for our Parallel and Distributed Computing team final.

**Stack.** Python standard library (`multiprocessing`, `heapq`, `http.server`) and plain HTML, CSS, and JavaScript.

## Run it

With Python 3.8+ and a browser, clone or download this repo and run the following from its root. There are no packages to install.

```sh
python app.py
```

Use `python3` if that's your Python command. Open the local URL printed in the terminal if the browser doesn't open automatically. In the demo, choose a batch size and worker count, then compare both runs. The first run may wait for synthetic data to finish generating. Press Ctrl+C in the terminal to stop.

Run `python parallel.py` for the terminal benchmark or `python test_app.py` to check input validation and that both modes return identical results.

## Key decisions

- **Share the core algorithm.** The sequential run grades, counts passing scores, and sorts the full batch. Each parallel worker runs the same function on its own chunk.
- **Merge sorted results.** The parent process adds the workers' pass counts and uses `heapq.merge` to assemble one ranking. Both modes break score ties by student ID.
- **Compare the same work.** Both runs use the same synthetic batch and time processing after data generation. The demo checks the full rankings and pass counts before reporting whether they match. Starting workers and moving data can outweigh the savings for small batches.

## Lessons learned

The first parallel version copied the grading, pass-counting and sorting code into each worker, so the same algorithm lived in two places. I changed each worker to call `process_sequential` on its own chunk. [Commit `5e3c5d7`](https://github.com/Vinzy0/exascore/commit/5e3c5d75bcfcd35cbaf6811860ae579eeefadade)
