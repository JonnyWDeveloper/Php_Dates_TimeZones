# World Dates & Time Zones

Compare dates and time zones in different parts of the world. The project includes a PHP implementation and a browser-based demo.

## Live demo

[Open the date and time zone comparison demo](https://jonnywdeveloper.github.io/Php_Dates_TimeZones/). The GitHub Pages demo runs in your browser and does not require PHP.

## Features

- Compare dates across two time zones
- View UTC offsets and the time difference between locations
- Select from the time zones supported by the browser or PHP runtime
- Validate required fields in the PHP version

## Run the PHP version locally

Install PHP, clone this repository, and from the repository directory run:

```sh
php -S localhost:8000
```

Then open [http://localhost:8000/Date_Class_Display.php](http://localhost:8000/Date_Class_Display.php).

The PHP implementation is in `Date_Class_Display.php`, `Date_Class_Logic.php`, `Date.php`, and `Validator.php`. The root `index.html` is the standalone browser demo published on GitHub Pages.