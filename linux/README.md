# Linux Tools

The standard tools in Linux are surprisingly huge.  The simplest one
`true` from GNU coreutils is 35k large, whereas moving a file with
`mv` needs an enormous 140k.  Storing and executing such large files
leads to unnecessary disk and CPU overhead.

To show that these overheads are not essence but accidental we aim to
to reduce the binary size of these tools by at least an order of
magnitude without losing much on the performance side.

| Name   | Bytes | Description             | Announcement |
| :----- | :--- | :---------------------- | :--- |
| arch | 656 | Print the machine hardware. | [To the tiny ones.](https://www.linkedin.com/posts/bkauer_tiny-programming-lessismore-activity-7296196486801862657-pa_F) |
| basename | 1784 | Get the filename for a path. | [To the tiny ones.](https://www.linkedin.com/posts/bkauer_tiny-programming-lessismore-activity-7296196486801862657-pa_F) |
| bw-mmap | 7216 | Measure the bandwidth for accessing files and anonymous memory through various means. | [Optimized for decades or too complex to be fast?](https://www.linkedin.com/posts/bkauer_linux-performance-lessismore-activity-7306305414558633985-LtVI) |
| coreutils-picobox | 404528 |  | [One of these projects is a reimplementation of the GNU Coreutils](https://www.linkedin.com/posts/bkauer_lessismore-linux-share-7533228106803978240-h2fP) |
| echo | 2672 | Output arguments to stdout. | [Speeding up echo](https://www.linkedin.com/posts/bkauer_performance-rust-lessismore-activity-7269647523437240320-r5NI) |
| false | 198 | Exit un-successfully. | [To the tiny ones.](https://www.linkedin.com/posts/bkauer_tiny-programming-lessismore-activity-7296196486801862657-pa_F) |
| head | 4504 | Output the first parts of the given files. | [To splice or not to splice?](https://www.linkedin.com/posts/bkauer_splice-optimization-lessismore-activity-7278440673777782784-2YWv) |
| hello | 246 | Hello world! | [To the tiny ones.](https://www.linkedin.com/posts/bkauer_tiny-programming-lessismore-activity-7296196486801862657-pa_F) |
| hyperfine | 6536 | Benchmark a single process. | [Better own your tools.](https://www.linkedin.com/posts/bkauer_benchmark-tools-lessismore-activity-7292936912191844352-D2JP) |
| link | 928 | Show, make, change and remove the interfaces of the kernel, like `ip link` of iproute2. | [To the tiny ones.](https://www.linkedin.com/posts/bkauer_tiny-programming-lessismore-activity-7296196486801862657-pa_F) |
| nc | 6784 | TCP connections and listens. | [When latency matters.](https://www.linkedin.com/posts/bkauer_lessismore-latency-ladybug-activity-7290761665099235329-CPRy) |
| pv | 4752 | Show amount of data flowing through a pipe. | [To splice or not to splice?](https://www.linkedin.com/posts/bkauer_splice-optimization-lessismore-activity-7278440673777782784-2YWv) |
| pwc | 8224 | Word and line count in parallel. | [Counting words in parallel.](https://www.linkedin.com/posts/bkauer_pwc-optimize-lessismore-activity-7299184769953595392-LH5t) |
| true | 195 | Exit successfully. | [To the tiny ones.](https://www.linkedin.com/posts/bkauer_tiny-programming-lessismore-activity-7296196486801862657-pa_F) |
| unlink | 848 | Remove files. | [To the tiny ones.](https://www.linkedin.com/posts/bkauer_tiny-programming-lessismore-activity-7296196486801862657-pa_F) |
| vfork | 4472 | Execute a process many times. | [How can we start processes faster?](https://www.linkedin.com/posts/bkauer_lessismore-activity-7259185264223301632-DYqK) |
| wc | 7328 | Word count. | [How to optimize wc?](https://www.linkedin.com/posts/bkauer_wc-optimize-lessismore-activity-7274786985649623041-xxT1) |
| yes | 1112 | Output a string forever. | [yes: our software is bloated](https://www.linkedin.com/posts/bkauer_complexity-optimization-lessismore-activity-7272653052879286273-PxwA) |

> [!NOTE]
> Please note that this implementation does not aim to be a drop-in
> replacement.  There are just too many home-grown features that extend
> beyond POSIX compatibility.
