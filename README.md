# Fieldwork Dive Deeper

Notebooks that **teach the method a Fieldwork widget uses**: what the operation is called in
the discipline, what it does on real data, and what the assumption it inherits costs when you
change it.

This is not the [Validation Lab](https://github.com/digital-twin-ph/validation-lab). That
repository recomputes Fieldwork's results independently and reports agreement against a stated
tolerance; it answers to a reviewer checking a number. These notebooks answer to a practitioner
learning a method, and the two have different acceptance tests:

| | Parity notebook (the Lab) | Dive Deeper notebook (here) |
| --- | --- | --- |
| Reader | a reviewer checking a number | a practitioner learning a method |
| Passes when | an independent implementation agrees within a stated tolerance | a reader can name the operation, run it, and say what the assumption costs |
| Fails usefully by | disagreeing, published with both values | explaining the tool and not the subject |

The design record for the split lives in the Fieldwork repository, at
`docs/experiments/94-where-explanation-belongs.md`, together with what the separation costs.

## What a notebook here owes

Every notebook carries all six. A notebook that cannot state its objectives is a
demonstration, not a lesson.

1. **Stated learning objectives**, written before the cells rather than inferred from them.
2. **The operation named in the discipline's terms**, so a reader can recognise it elsewhere
   and look it up without this project's vocabulary.
3. **That operation run on its own**, in cells, on real data — not described, executed.
4. **The assumption varied**, with the effect on the answer shown as a number.
5. **References a reader can follow outward**: the method's literature, the data's source, the
   standard where one exists. A notebook that cites only this project teaches the tool and not
   the subject.
6. **Links to the notebooks it depends on or extends**, once there are enough of them for a
   link to mean anything. Deferred deliberately, and recorded as deferred.

## What a notebook here does not do

It does not establish that Fieldwork is correct. That is the Lab's job, and the separation is
the point: a lesson that is wrong for a learner can be rewritten here without touching evidence
a release depends on.

## Layout

    content/
      mean-center.ipynb    where the centre of an outbreak is, and what moves it
      data/                fixtures, with the notice that governs each one
    scripts/
      run_notebooks.py     execute every notebook and fail on any error cell

## Running

In a browser, which is the environment a learner gets:

    python3 -m venv .venv && . .venv/bin/activate
    pip install -r requirements.txt
    jupyter lite build --contents content --output-dir _output
    python3 -m http.server --directory _output 8000

Headlessly in CPython, which is faster to iterate on and **is not the browser kernel** — the
package versions differ, so passing here is necessary and not sufficient:

    pip install -r requirements-checks.txt
    python scripts/run_notebooks.py

## Licence

Apache-2.0, except the fixtures under `content/data/`, each of which carries the notice that
governs it. Those are redistributed verbatim with attribution and are not relicensed.
