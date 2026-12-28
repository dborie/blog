# borie.pro — articles

The source Markdown of the articles published on [borie.pro](https://borie.pro/),
kept here so anyone can read the texts, follow their history, and see how
they evolve after feedback. The data of the benchmarks is here too.

## Structure

```
articles/
  <slug>/            one folder per published article
    index.md         the article, as fed to the site generator
    *.svg, *.png…    the article's diagrams and images
    annexes/         side cases and worked examples, when the article has some
      <id>.md
benchmarks/
  <id>/              one folder per published benchmark
    results.json     the results the benchmark page is built from
    replays/         for the Rubik's Cube: every recorded run, one file each
```

The benchmark pages are at [borie.pro/benchmarks](https://borie.pro/benchmarks/).
Their data is the same as the site serves: the figures of each run, what the
model was given, what it wrote and the cube along the way.

The nicely rendered versions live on the site — [borie.pro](https://borie.pro/).

## License

The texts and the benchmark data are licensed under [CC BY 4.0](LICENSE): share
them, quote them, adapt them, republish them, commercially or not, as long as
you credit "Damien Borie — borie.pro" and link back to the original article or
benchmark page.
