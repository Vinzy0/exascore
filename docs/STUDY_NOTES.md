# ExaScore study notes

ExaScore answers two questions. Do both modes produce the same grades, pass counts, and rankings? How does the time change when multiple processes share the work?

## Main data flow

1. [`students.py`](../students.py) creates synthetic records with an ID, name, quiz score, project score, midterm score, and answer sheet. Fixed random seeds make the answer key and generated records repeatable.
2. [`sequential.py`](../sequential.py) calls `grade_student` for each record. The grader marks the answer sheet, combines the exam percentage with the other scores, rounds the weighted score to two decimals, and looks up its grade. The sequential function counts scores at or above the threshold (75 by default) and returns the sorted results and count.
3. [`parallel.py`](../parallel.py) divides the same batch into roughly equal chunks and sends them to a process pool. Each worker runs `process_sequential` on its chunk. The parent adds the counts and merges the sorted chunks into one ranking.
4. [`app.py`](../app.py) serves the [browser demo](../web/index.html) on localhost and starts generating students in the background. The browser waits for the data, requests the sequential run first, then requests the parallel run for the same batch size. The server keeps the last sequential result in memory and compares both full rankings and pass counts. The browser shows the timings, speedup, efficiency, and whether the results match.

## Three hardest parts

### 1. Splitting work across processes

Rounding the chunk size up covers the whole batch even when it divides unevenly. Each job contains a chunk and the threshold. A worker returns a ranking and count for that chunk. The parent can add those counts because each student belongs to one chunk. On Windows, the `if __name__ == "__main__":` guard keeps worker imports from rerunning startup code.

### 2. Preserving the exact ranking

The sort key is `(-final_score, student_id)`. Sorting ascending by the negative score puts the highest score first, and the ID gives tied scores a predictable order. Each chunk uses that same key before `heapq.merge` combines the sorted chunks. With that shared order, both runs can agree even when students with tied scores land in different chunks.

### 3. Timing the same work

The benchmark times the processing calls after generating and selecting the batch. The parallel timing includes starting the pool, passing data to and from workers, and merging the results. Those costs can dominate on small batches. The local demo runs the two paths one after the other so their work doesn't overlap.

## Interview questions

1. **What did you build?** I built the Python benchmark and local web demo for our Parallel and Distributed Computing team final.
2. **How is an exam graded?** Compare each answer with the key and turn the number correct into a percentage. The quiz and project each contribute 20%, while the midterm and final exam each contribute 30%. Map the rounded weighted score to a grade.
3. **Why use processes?** Grading is CPU-bound Python work. Separate processes can execute it on multiple cores at the same time.
4. **What happens if the batch doesn't divide evenly?** The chunk size rounds up. The last chunk can be smaller, and there can be fewer chunks than requested workers.
5. **What code do both modes share?** Both call `process_sequential`. The single process handles the full batch in sequential mode, and each worker handles its own chunk in parallel mode.
6. **How do you resolve ties?** Sort by weighted score from highest to lowest, then by student ID from lowest to highest.
7. **Why use `heapq.merge`?** Each worker already sorted its chunk. The merge combines those ordered results without sorting the full batch again.
8. **How can parallel be slower?** Creating processes, transferring data, and combining results can take longer than the time saved by sharing the grading work.
9. **What are speedup and efficiency?** Speedup divides sequential time by parallel time. Efficiency divides speedup by the number of workers.
10. **How do you verify correctness?** Compare the entire ranking and pass count across modes. [`test_app.py`](../test_app.py) checks that agreement, rejects an unsupported batch size and invalid worker count, and checks that a parallel request needs a sequential run first.
