# Python Basics for Science

A beginner-friendly collection of Jupyter notebooks for students learning Python for science and computational biology. The notebooks accompany the **BioCreator** tutorials and progress from storing a value to writing reusable functions.

**Start here** [Open the Variables notebook](1_variables.ipynb) · [Browse the lessons](#lesson-guide) · [Run locally](#run-locally)

## Lesson guide

New to Python? The [syntax guide](python_rules.ipynb) covers indentation, comments, keywords, and basic input.

| Lesson | What you’ll practise |
| --- | --- |
| [1. Variables](1_variables.ipynb) | Assign names to values and use them later |
| [2. Strings](2_strings.ipynb) | Index, slice, and edit text |
| [3. Numbers](3_numbers.ipynb) | Work with numeric types, arithmetic, and conversions |
| [4. Lists and tuples](4_list_and_tuples.ipynb) | Store and access ordered collections |
| [5. Dictionaries](5_dictionary.ipynb) | Look up and update values by key |
| [6. Operators](6_operators.ipynb) | Use arithmetic, comparison, logical, and assignment operators |
| [7. Conditions](7_conditions.ipynb) | Make decisions with `if`, `elif`, and `else` |
| [8. Loops](8_for_and_while_loop.ipynb) | Repeat work with `for` and `while` |
| [9. File handling](9_file_handeling.ipynb) | Read, write, and append to text files |
| [10. Functions](10_def_function.ipynb) | Define reusable functions with arguments and return values |

## Run locally

With Python 3 installed, clone the repository and open it in JupyterLab.

```bash
git clone https://github.com/ankitCUHP/Python-Basics.git
cd Python-Basics
python -m pip install jupyterlab
jupyter lab
```

Open a notebook and run the cells from top to bottom. Try changing one value and predicting the output before running the cell again. See [JupyterLab installation help](https://jupyter.org/install) for other setup options.

For the file-handling lesson, replace the `/home/ankit/...` example paths with paths on your computer. Use a local text or FASTA file for the reading examples and a writable location for the output examples.

## Feedback

If a lesson is unclear or you find a broken example, [open an issue](https://github.com/ankitCUHP/Python-Basics/issues) with the notebook name and the cell you were using.
