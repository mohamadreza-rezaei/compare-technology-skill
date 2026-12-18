# Benchmark protocol

Define the question and pass criteria first. Examples include p95 latency at 500 concurrent users, sustained database query throughput within an error budget, or cost at the same target quality and throughput.

- Use a representative workload, including the actual request or query mix, input size, data scale, traffic pattern, and expected concurrency. Include steady traffic and bursts when relevant. For AI systems, compare at a defined quality floor with the same evaluation inputs.
- Keep output semantics, hardware or resource budget, client location, and measurement method comparable. Use production-relevant configuration for each option. Record versions, specs, tuning, indexes, cache state, warm-up, ramp, duration, repetitions, and whether the client or server saturated. Explain differences that prevent direct comparison.
- Report throughput, latency percentiles such as p50/p95/p99, errors and timeouts, resource use, and cost as applicable. Report cold and warm runs separately when they matter. Check the spread across runs and whether observed differences cross the decision threshold.
- Use isolated environments or explicitly authorized targets. Keep the commands, workload, configuration, and results close to the report so a teammate can rerun the comparison.
- For published tests, capture the source URL, version, workload, environment, and metric. Treat incompatible measurements as context. If a decisive test could not be run, spell out the inputs, procedure, pass threshold, and the decision the result would change.
