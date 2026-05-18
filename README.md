# Efficient Data Storage Strategies for Time Series Feather ORC and Parquet

Published: 2025-02-15
Medium: [https://medium.com/@kyle-t-jones/efficient-data-storage-strategies-for-time-series-feather-orc-and-parquet-4c97ec85bb05](https://medium.com/@kyle-t-jones/efficient-data-storage-strategies-for-time-series-feather-orc-and-parquet-4c97ec85bb05)

## Business context

Everyone defaults to CSV when they start with data science. But it is far from the most efficient data storage format.

<figcaption>Photo by <a class="markup--anchor markup--figure-anchor" rel="photo-creator noopener" target="_blank">Mika Baumeister</a> on <a class="markup--anchor markup--figure-anchor"

As you advance in your data science journey, you should check out alternative file storage options. CSV or Excel struggle with large datasets due to slow read/write speeds and lack of optimized compression --- which is a problem since time series data often consists of lots of rows (Millions-billions of rows is common for things like IoT and finance), frequent reads/writes, and bloat (raw time series data is often needlessly large).

## About

Place the code for this article in this repository.
The original article export is saved as `article.md`.

## Files

Add your `.ipynb`, `.py`, `.yaml`, `.js`, `.ts`, or other project files here.

## Disclaimer

Educational/demo code only. Not financial, safety, or engineering advice. Use at your own risk. Verify results independently before any production or operational use.

## License

MIT — see [LICENSE](LICENSE).