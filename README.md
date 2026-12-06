# MapReduce word count demo (Group 5)

Single Python 3 file, standard library only. It simulates the MapReduce paper
(Dean and Ghemawat, OSDI 2004) on four short documents.

## How to run

```
python mapreduce_wordcount_demo.py
python mapreduce_wordcount_demo.py --no-combiner
python mapreduce_wordcount_demo.py --splits 2
python mapreduce_wordcount_demo.py --splits 2 --no-combiner
python mapreduce_wordcount_demo.py --hash md5
python mapreduce_wordcount_demo.py --help
```

On Linux/macOS use `python3`. Every option starts with TWO hyphens.

| Option | Meaning | Default |
|---|---|---|
| `--no-combiner` | switch the combiner off, so every map pair is shipped | combiner on |
| `--splits M` | number of map tasks M (1 to 4); with `--splits 2` two documents form one split | 4 |
| `--reducers R` | number of reduce tasks R | 3 |
| `--hash alpha` or `--hash md5` | partitioner: toy rule or MD5 | `alpha` |

## The partitioner (one rule everywhere)

* `--hash alpha` (default): reducer = (alphabet position of the first letter) mod R, with a = 1, ..., z = 26.
  With R = 3 this is the rule used in Problem 3 of the exercise sheet, so the demo output matches the hand solution.
* `--hash md5`: reducer = MD5(key) mod R. This is the realistic choice, because Python's built-in `hash()` for
  strings changes between runs (hash randomisation), so the same word could go to different reducers.
  The keys land in other reducers than with `alpha`, but the final counts are identical.

## What each phase means

| Printed phase | Paper | What happens |
|---|---|---|
| 1. MAP & COMBINER PHASE | 3.1 steps 2-4, 4.3 | each map task emits (word, 1); the combiner adds equal words locally; the "pairs shipped" line compares raw and combined pairs |
| 2. SHUFFLE & PARTITION PHASE | 3.1 steps 4-5 | the M x R table of regions, and what each reducer receives |
| 3. SORT & REDUCE PHASE | 3.1 steps 5-6, 4.2 | keys sorted inside each partition, Reduce called once per key, one file part-0000X per reducer |
| 4. FINAL OUTPUT | 3.1 step 7 | all R output files together, checked against a plain sequential count |
| EXTRA: FAULT TOLERANCE | 3.3 | a worker with a completed map task dies, the task is re-run, counts stay the same |

## Expected output (default run)

* Pairs: raw map output 25; shipped 18 (28.0% reduction) with M = 4.
* With `--no-combiner`: shipped 25 (0.0%).
* With `--splits 2`: shipped 13 (48.0% reduction), regions 2 x 3 = 6.
* Reducer 0 gets counts, finish, reduce, run; reducer 1 gets and, data, map; reducer 2 gets keys, tasks, the, workers.
* Final counts: and 1, counts 1, data 1, finish 1, keys 2, map 5, reduce 3, run 2, tasks 4, the 4, workers 1 (25 words).
* Last lines: "Re-executed output identical to the lost output: True" and
  "Final counts after recovery equal the counts without failure: True".

Windows: the program uses the `if __name__ == "__main__":` guard and `multiprocessing.freeze_support()`.
It was also tested with the "spawn" start method, which Windows uses.
