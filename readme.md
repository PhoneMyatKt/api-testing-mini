API Testing Mini-Suite (Postman + Newman)
* What it tests:
    GET /posts → status 200, response is array, fields present
    POST /posts → status 201, response contains id, title matches payload
    GET /posts/1 → status 200, id === 1

* How to run:
    npm install -g newman newman-reporter-html
    newman run collections/api-testing-mini-collection.json -r cli,html --reporter-html-export reports/report.html

* Files:
    collections/api-testing-mini-collection.json — Postman collection
    reports/report.html 