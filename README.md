\# Student Resource Navigator



The Student Resource Navigator helps Texas State University students find

campus resources for registration, technology, graduate support, and billing.

It was developed by Team 1 for CS 5391, Survey of Software Engineering.



\## Live demo



Student Success Hub: https://zaeroni.github.io/student-resource-navigator/student-success-hub/

Student Resource Navigator: https://zaeroni.github.io/student-resource-navigator/





From the hub, select \*\*Student Resource Navigator\*\*. Use the

\*\*Student Success Hub\*\* link in the navigator to return to the hub.



\## Features



\- Search resource titles, descriptions, and tags.

\- Filter by category or combine a category filter with a keyword search.

\- View each resource's summary, category, official link, and last-checked date.

\- Browse with a keyboard or on a mobile device.



\## Run locally



1\. Clone the repository and open it in VS Code.



&#x20;  ```bash

&#x20;  git clone https://github.com/Zaeroni/student-resource-navigator.git

&#x20;   ```

2\. Run  \*\*Open with Live Server\*\* in lower right corner of app window. 

4\. Navigate to computer http://(local ip address):5500/student-success-hub/index.html

To test navigation from the hub,



Use a local web server because the app loads its resource catalog from

`data/resources.json` using `fetch()`.



\## Run the tests



With Node.js and npm installed, run these commands from the repository root.



```bash

npm ci

npm test

```



The automated tests use Vitest and jsdom to check the search portal markup and

the content displayed on resource cards.



\## Dependencies and project files



The site uses HTML, CSS, and JavaScript. Node.js, npm, Vitest, and

jsdom are used for local testing.



| Path | Purpose |

| --- | --- |

| `index.html` | Student Resource Navigator entry point |

| `student-success-hub/index.html` | Shared landing page with links to the class projects |

| `data/resources.json` | Resource catalog used by the navigator and available for other teams to reference |

