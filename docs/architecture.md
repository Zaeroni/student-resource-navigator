# Architecture Overview: Student Resource Navigator (Team 1)

## Summary

The Student Resource Navigator is a static web app that lets online and AOP students search and filter official Texas State resources. It runs entirely in the browser and reads one JSON data file. It is one of three components linked from the Student Success Hub.

## Layout

```
student-resource-navigator/
  index.html              Navigator entry page
  search.js               Loads data, builds categories, filters
  results.js              Builds the result cards
  data/resources.json     Resource records (shared data format)
  css/                    Page, results, and hub styles
  student-success-hub/
    index.html            Hub page linking to each component
  test/                   Automated tests
  docs/                   Implementation, testing, integration docs
```

## How it fits together

```
Hub (student-success-hub/index.html)
   |-- Student Resource Navigator (index.html)
   |      ^-- Back to Hub link
   |-- Academic Planner (Team 2, own site)
   |-- Student Support Navigator (Team 3, own site)
```

1. The hub page links to each component's entry page.
2. The Navigator's `index.html` loads `search.js` and `results.js` as modules.
3. `search.js` fetches `data/resources.json` and fills the category dropdown from the records.
4. When the user searches or picks a category, `search.js` keeps records where the category matches and every search word appears in the title, description, or tags.
5. `results.js` turns each matching record into a result card with an official link.
6. The "Back to Hub" link in the Navigator header returns the user to the hub.

## Boundaries

- No backend, login, or database.
- No personal data collected.
- Each component runs independently. Integration happens through links and the shared data format described in `integration-contract.md`.

## Accessibility

The page uses a labeled search form, a labeled category select, semantic headings, and a status message (`role="status"`) that announces how many results were found.