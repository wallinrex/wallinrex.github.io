---
title: "Verification"
description: ""
summary: ""
date: 2026-12-08T21:15:00-06:00
lastmod: 2026-12-08T21:15:00-06:00
draft: false
weight: 4
params:
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
---

## Testing Strategies

Among other things, I was responsible for testing the backend functionality associated with the admin page. According to pytest, we have 100% code coverage on the entire backend, which of course includes this functionality.

![Screenshot of pytest coverage results](pytest-results.png)

For the most part, these are relatively standard unit tests, although some extra complexity arises from wanting to test functions that involve connecting to the database. The idea is that each code file has a corresponding test file, and that each test checks one branch of one function. The coverage report from pytest makes it easy to see whether you are missing any branches, and add tests as necessary. Here is an example of a test that creates a fake database session in order to test file uploading capability without repeatedly uploading test files to the database.

```python
def test_file_to_database_reads_and_adds_rows(monkeypatch, tmp_path):
    csv_path = tmp_path / "data.csv"
    csv_path.write_text(
        "Bottle,True,[1],False,0.05,Rinse,bottle.png\n"
        "Campus Center,(641) 269-XXXX,https://maps.example,41.74,-92.72,recycling,123 Main St\n"
        "\n"
    )
    added = []

    class FakeSession:
        def add(self, row):
            added.append(row)

    class FakeSessionMaker:
        def begin(self):
            return nullcontext(FakeSession())

    monkeypatch.setattr(parse, "PosixPath", lambda _: csv_path)
    monkeypatch.setattr(parse, "_editor_password", lambda: "password")
    monkeypatch.setattr(parse, "create_engine", lambda *args, **kwargs: object())
    monkeypatch.setattr(parse, "sessionmaker", lambda **kwargs: FakeSessionMaker())

    assert parse.fileToDatabase() is None
    assert [type(row) for row in added] == [Item, Location]
```

Since we have 100% coverage, there is nothing to explain in terms of code that is not covered.

## Testing Infrastructure

In terms of tests being automated as part of build validation, we have a Github workflow that runs all of our standard tests on both the frontend and backend, as well as type checking, some end-to-end testing, and some security testing. This workflow triggers every times someone submits a pull request or commits to main, so that we make sure that we are only putting working code into main. In terms of 1-click automation, we're a little less advanced. To run all the backend tests, we run `uv run pytest -v` and for the frontend, `npm run lint`. Not quite 1-click, but two terminal commands isn't too far off.

A time when the automated tests were really useful was while I was working on my big PR for the admin tools page. After I resolved the merge conflicts and merged main into my branch, the tests were run automatically and several tests failed on the backend. I looked at the error message and saw "access denied for user 'editor'@'localhost' (Using password: NO)." Of course, the user should be using its password when it tries to connect to the server. Keely and I had used slightly different solutions to hide passwords in the `config.py` file, and when I resolved a merge conflict, I accidentally broke part of the functionality. I probably would have caught the issue eventually, but the tests running automatically helped me notice and resolve the problem much more quickly.
