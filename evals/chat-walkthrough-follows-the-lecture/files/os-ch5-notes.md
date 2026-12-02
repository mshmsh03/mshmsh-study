# Operating Systems, Chapter 5: CPU Scheduling

Lecture notes exported from the slides. Dr. R. Hassan. 12 slides.

## Slide 1: Title

Operating Systems. Chapter 5: CPU Scheduling.

## Slide 2: Why the OS schedules

- Only one process runs on a CPU core at a time. The others wait in the ready queue.
- The CPU scheduler picks the next process from the ready queue.
- A process alternates between a CPU burst and an I/O burst.
- Goal: keep the CPU busy.

## Slide 3: When a scheduling decision happens

There are 4 moments:

1. A process goes from running to waiting (it asks for I/O).
2. A process goes from running to ready (an interrupt).
3. A process goes from waiting to ready (its I/O finished).
4. A process terminates.

Non-preemptive scheduling: decisions only at moments 1 and 4.
Preemptive scheduling: decisions at all 4 moments.

## Slide 4: The dispatcher

The dispatcher gives the CPU to the process the scheduler chose. It does 3 things:

- switches context
- switches to user mode
- jumps to the right place in the program

Dispatch latency = the time to stop one process and start another.

## Slide 5: Scheduling criteria (IMPORTANT)

In this course we use FOUR criteria:

- CPU utilization: maximize
- Throughput (processes finished per time unit): maximize
- Turnaround time (from submission to completion): minimize
- Waiting time (time spent in the ready queue): minimize

Note: the textbook adds a fifth, response time. It is not examined in this course.

## Slide 6: First-Come, First-Served (FCFS)

- The process that asks first gets the CPU first. Non-preemptive.
- Example: P1 = 24 ms, P2 = 3 ms, P3 = 3 ms, all arrive at time 0 in that order.
- Waiting times: P1 = 0, P2 = 24, P3 = 27.
- Average waiting time = (0 + 24 + 27) / 3 = 17 ms.
- Convoy effect: short processes wait behind one long process.

## Slide 7

[This slide is a picture: a Gantt chart. The export has no text for it.]

## Slide 8: Shortest-Job-First (SJF)

- The process with the shortest next CPU burst runs first.
- SJF gives the minimum average waiting time.
- Same processes as slide 6, order P2, P3, P1. Waiting times: P2 = 0, P3 = 3, P1 = 6.
- Average waiting time = (0 + 3 + 6) / 3 = 3 ms.
- Problem: the length of the next burst is not known. It is predicted from earlier bursts.
- Preemptive SJF is called Shortest-Remaining-Time-First (SRTF).

## Slide 9: Priority scheduling

- Each process has a priority number. In this course a SMALLER number means a HIGHER priority.
- Problem: starvation. A low-priority process may never run.
- Solution: aging. The priority of a waiting process rises over time.

## Slide 10: Round Robin (RR)

- Each process gets a time quantum q, usually 10 to 100 ms, then goes to the back of the ready queue.
- Very large q: RR behaves like FCFS.
- Very small q: too many context switches.
- Rule of thumb: 80% of CPU bursts should be shorter than q.

## Slide 11: Summary

| Algorithm | Preemptive? | Main problem |
| --- | --- | --- |
| FCFS | No | Convoy effect |
| SJF | No (SRTF is the preemptive form) | Next burst unknown |
| Priority | Either | Starvation |
| RR | Yes | Choosing q |

## Slide 12: References

Silberschatz, Galvin and Gagne, Operating System Concepts, chapter 5.
