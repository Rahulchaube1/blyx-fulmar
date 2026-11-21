## Commit offsets without skipping unfinished deliveries

Returns [next commit, observed gaps, stale deliveries, per-trace high water]. Acknowledgements at or beyond start must refer to delivered offsets in this trace. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `fulmar-demo.blyx`.
2. Type `blyx-fulmar-demo` and select **Fulmar — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
5
1
2
7
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-fulmar)
