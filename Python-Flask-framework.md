
![flask framework](https://upload.wikimedia.org/wikipedia/commons/3/3c/Flask_logo.svg)

What is Python Flask and what does it do in the project:``
Flask is a small web framework in Python, that is, a "skeleton" for web applications.
In the project, Flask does the following:

Creates the web server → `Opens e.g. http://0.0.0.0:5000/` to serve the pages.
Serves HTML pages → Such as `dashboard.html`, `phone_loc.html `(GPS broadcaster).
Connects WebSocket (via Socket.IO) → For live communication with JavaScript frontend.
Reads the video stream (OpenCV) → Gets image from camera/mobile and sends it to the browser.
Gets data from controller and sends commands to MQTT/ESP.
So:

Flask is the brain of the server that integrates UI + camera + controller + GPS + ESP via MQTT.