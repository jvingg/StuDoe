# StuDoe — Jouw studiepartner

StuDoe is an early-stage open-source educational technology project. Its goal is to make affordable, accessible and reliable tutoring available to secondary school students by connecting them with higher education students in Flanders, Belgium.

## Project status

**Prototype / proof of concept.** This project began as a student entrepreneurship concept. It is not a production tutoring marketplace. All tutor names, prices, and lesson times in the demo are fictional. No actual tutors, bookings, payments or user accounts are connected.

## Try the prototype

Download this repository or clone it with Git:

    git clone https://github.com/jvingg/StuDoe.git

Open `index.html` in a recent browser. No installation, build step, API key or server is required.

## Implemented features

- Responsive Dutch-language interface for desktop and mobile.
- Six fictional tutor profiles with subjects, locations and example hourly prices.
- Search and filter by subject and lesson format (online or in person).
- Simulated lesson scheduling with date and time selection.
- Local demo booking history and a reset button.

## Roadmap

- [ ] Improve accessibility and add automated tests.
- [ ] Design student and tutor account flows.
- [ ] Develop a secure backend and real availability management.
- [ ] Define tutor qualification checks and child safeguarding procedures.
- [ ] Evaluate privacy and data protection requirements before collecting student data.
- [ ] Explore booking confirmations, secure payments and tutoring bundles.
- [ ] Translate the interface and gather feedback from prospective users.

## Technology

The prototype uses plain HTML, CSS and JavaScript. Demo bookings are stored in the browser's localStorage; they are not sent to any server. Do not enter real personal data into the demo.

## Contributing

Constructive feedback, accessibility improvements, bug reports and pull requests are welcome. For substantial changes, open an issue first to discuss the approach. Please use fictional data in examples and tests, and never commit credentials or personal information.

## License

MIT — see [LICENSE](LICENSE).
