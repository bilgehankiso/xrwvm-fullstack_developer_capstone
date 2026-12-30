# Cars Dealership Capstone

## Project Overview

A coursework prototype for browsing dealerships and submitting dealership reviews. The repository contains a
Django web/API backend, a Node/Mongoose dealership-and-review service, and a small Flask sentiment endpoint.

## Features and Flow

- Django serves the home/about/contact pages and exposes dealer, car, review, registration, login, and logout
  routes under `/djangoapp/`.
- Django requests dealership/review data from the Node service and sends review text to the sentiment service.
- The Node service exposes dealer/review routes and uses Mongoose; JSON seed/data files are also tracked.
- The Flask sentiment endpoint classifies a review using a small built-in positive/negative word list.

## Technology Stack

- Python and Django; root `requirements.txt` declares Django `>=5.2,<6.1`, `django-cors-headers`, and requests.
- Node.js, Express-style routes, and Mongoose are used in `server/database/app.js`; no Node package manifest is
  included.
- Flask and Flask-CORS are imported by the sentiment service, but no service-specific dependency file is present.
- The checked-in Django settings configure the local application database; no deployment database settings are
  documented.

## Repository Structure

- `server/manage.py` and `server/carsDealership/`: Django project and settings.
- `server/djangoapp/`: Django views, routes, models, and service-request helpers.
- `server/database/`: Node service and JSON data files.
- `functions/sentiment-analyzer/app.py`: Flask sentiment route.
- `server/frontend/`: partial frontend source and static About/Contact pages; no frontend package manifest.
- `screenshots/`, `submission/`, and `submission_guide.md`: project evidence and coursework material.

## Setup and Run

For the Django service, install Python and the root dependencies, then run:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cd server
python manage.py migrate
python manage.py runserver
```

The Django service calls the Node and sentiment services through URLs in `server/djangoapp/restapis.py`.
Those services need their own runtime dependencies and compatible local URLs; the repository does not provide
package manifests for them. No single command starts the complete system.

## Architecture and Integrations

The browser-facing Django layer orchestrates HTTP requests to the Node data service and sentiment endpoint.
The Node service uses Mongoose; the Flask route is `GET /analyze/<text>` and returns a JSON sentiment label.
The sentiment implementation is keyword-based, not an IBM Watson model. No complete React application or
deployment definition is present in the tracked source.

## API Routes

| Method | Django path |
| :--- | :--- |
| GET | `/djangoapp/get_dealers`, `/djangoapp/get_dealers/<state>` |
| GET | `/djangoapp/dealer/<dealer_id>`, `/djangoapp/reviews/dealer/<dealer_id>`, `/djangoapp/get_cars` |
| POST | `/djangoapp/register`, `/djangoapp/login`, `/djangoapp/add_review` |
| GET | `/djangoapp/logout` |

## Roadmap and Known Limitations

- The Node and Flask services lack dependency manifests, making their setup non-reproducible from this repository
  alone.
- `server/frontend/` is partial source, not a complete frontend build.
- The CI workflow's test command is commented out; it does not establish application test coverage.
- The checked-in sentiment classifier uses a short word list and is only a demonstration.

## Verification Required

Confirm service endpoint URLs, MongoDB configuration, Django database settings, and Firebase/IBM Cloud or other
deployment details before attempting a full local or production deployment. No `LICENSE` file was found in the
repository.
