# sequencing-tools

consolidating various tools for language sequencing

Originally this work (some of which dates back over a decade) was going to be in [vocabulary-tools](https://github.com/jtauber/vocabulary-tools) but given you can sequence items other than vocabulary (like morphology or syntactic
constructions), it seems better to have a separate toolset.

I'm focusing initially on the algorithms and Python API using GNT data (temporarily included in the repo). But the goal will be to support any text (without or without linguistic annotation) and to provide a command-line tool and (eventually) web interface.

Work on this code is largely motivated by the [Greek Learner Texts Project](https://greek-learner-texts.org).

## Demo

[Iliad Sequencing](https://jtauber.github.io/sequencing-tools/demos/homer_seq.html) has every line of the *Iliad*, in the order the `next_best` algorithm gives. New word forms are highlighted, and lines that repeat an earlier one are grey.

All code is made available under an MIT license.

For more of my work on Ancient Greek, also see <http://jktauber.com/>