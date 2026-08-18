# Python

Table of Contents

- [Python](#python)
  - [Quick Resources](#quick-resources)
  - [Collections](#collections)
  - [Exceptions](#exceptions)
    - [Chain multiple in `except`](#chain-multiple-in-except)
    - [Add Notes with `e.add_note`](#add-notes-with-eadd_note)
  - [Concurrency](#concurrency)
    - [aiohttp](#aiohttp)
    - [asyncio](#asyncio)
        - [Tasks start immediately](#tasks-start-immediately)
        - [Pausing a running loop](#pausing-a-running-loop)
  - [Linters / Code formatters](#linters-code-formatters)
    - [Pylint](#pylint)
      - [Symilar](#symilar)
    - [Bandit](#bandit)
    - [Black](#black)

## Quick Resources

- [Python docs][python]
- [w3schools]
- [Python pass-by-value-reference][python-pbvr]
- [Python all vars are global-ish][python-globals]?
- [Python XML Processing][python-xml] with `xml.etree`

## Collections

| Type | Changeable? | Ordered? | Has Dupes? | Indexed? | Creation | Casting |
| --- | --- | --- | --- | --- | --- | --- |
| List | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | `[1, 2, 2]`<BR>or<BR>list((1, 2, 2))` | |
| Set | :x: but can add/remove | :x: | :x: | :x: | `{1, 2, 2}`<BR>or<BR>`set((1, 2, 2))` (only keeps `{1, 2}`) | | 
| Dictionary | :heavy_check_mark: | :heavy_check_mark: (>=3.7) | :x: | :heavy_check_mark: | `{'brand': 'suzuki', 'model': 'sv1000s'}`<BR>or<BR>`dict(brand = 'suzuki', model = 'sv1000s')` | | 
| Tuple | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | `(1, 2, 2)`<BR>or<BR>`tuple((1, 2, 2))` | |

## Exceptions

### Chain multiple in `except`

[Docs][python-docs-exceptions]<BR>
<img width="830" height="168" alt="image" src="https://github.com/user-attachments/assets/307e1eb1-f36d-4f20-aa8e-4b476510d7f4" />

### Add Notes with `e.add_note`

https://docs.python.org/3/tutorial/errors.html#enriching-exceptions-with-notes 

## Concurrency

### aiohttp

[aiohttp client docs][aiohttp-docs] and [aiohttp github repo][aiohttp-repo].

### asyncio

#### Tasks start immediately

:shaking_face: 

It took me asking Claude to really catch this. The [Python asyncio][python-docs-asyncio] docs said it, but I misinterpreted the words and example to mean that tasks weren't run until they were awaited.
<details><summary><i>Bit I misunderstood</i></summary>
<img width="1049" height="577" alt="image" src="https://github.com/user-attachments/assets/a6888389-436d-44af-8f4b-0fc0952b44be" />
</details>

My question to Claude: 
> I have a list of asyncio Tasks named `tasks`. I have chunked them into another list to break up the work (`chunked_tasks`) and sleep in between chunks. I have a `for chunk in chunked_tasks` which runs `await asyncio.gather(*chunk)` followed by `await asyncio.sleep(15)`, with some print statements letting me know where it is. Based on the print statements, it appears that the next chunk is already processing immediately after the sleep. I have also tried time.sleep(15) . Thoughts?

The response that made me go Ohhhhhh:
> The issue is almost certainly that tasks contains actual `asyncio.Task` objects (created via `asyncio.create_task()` or `loop.create_task()`), not coroutines. **_Tasks start executing the moment they're created and scheduled on the event loop — they don't wait for you to await them_**. Chunking and gathering them later just controls when you wait for their results, not when they run.
>
> So by the time your first `gather` returns, all the other "chunks" have already been happily running in the background. `sleep(15)` dutifully sleeps, but the work you thought was gated behind it finished ages ago.

And from there I was able to make [this code][hdub-tech-bxr-coros] work.

#### Pausing a running loop

When I was working on [Brute-XMLRPC][hdub-tech-bxr], before I implemented batching by count, I wanted to pause the running loop every random number of minutes. From what I can tell, that doesn't seem do-able "out of the box". I did stumble on [m2farzan's asyncio pause/resume gist][m2farzan-gist] and think it might actually be do-able, but it seemed like more of a lift than was necessary.

## Linters / Code formatters

### Pylint

On my first foray into Python, I decided I needed a linter to keep me in line. After asking Copilot what some of the options were, I went with [pylint] for basically two reasons: 

- Easy to set-up
- Strict

The [docs][pylint-docs] are great and easily searchable too.

### Bandit

[PyCQA/bandit][bandit] is a tool designed to find common security issues in Python code. Docs are [HERE][bandit-docs].

### Black

[Black] is a CODE FORMATTER, not a linter. I decided against this, because I kind of wanted to do the work myself for now, as a Python newb.

<!-- Links -->
[hdub-tech-bxr]: https://github.com/hdub-tech/Brute-XMLRPC-fork/
[hdub-tech-bxr-coros]: https://github.com/hdub-tech/Brute-XMLRPC-fork/commit/8bceab9e5987d34fade3c891e37fecbf809a6cfd
[python]: https://github.com/python/cpython/tree/main
[python-docs]: https://docs.python.org/3/library/index.html
[python-docs-asyncio]: https://docs.python.org/3/library/asyncio-task.html#creating-tasks
[python-docs-exceptions]: https://docs.python.org/3/tutorial/errors.html
[python-docs-exc-notes]: https://docs.python.org/3/tutorial/errors.html#enriching-exceptions-with-notes
[python-globals]: https://docs.python.org/3/faq/programming.html#what-are-the-rules-for-local-and-global-variables-in-python
[python-pbvr]: https://nedbatchelder.com/text/names
[python-xml]: https://docs.python.org/3/library/xml.etree.elementtree.html
[aiohttp-docs]: https://docs.aiohttp.org/en/stable/client.html
[aiohttp-repo]: https://github.com/aio-libs/aiohttp
[bandit]: https://github.com/PyCQA/bandit
[bandit-docs]: https://bandit.readthedocs.io/en/latest/
[Black]: https://github.com/psf/black
[m2farzan-gist]: https://github.com/m2-farzan/asyncio-pause-resume
[pylint]: https://github.com/pylint-dev/pylint
[pylint-docs]: https://pylint.readthedocs.io/en/latest/index.html
[w3schools]: https://www.w3schools.com/python/python_lists.asp