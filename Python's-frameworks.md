
![flask framework](https://upload.wikimedia.org/wikipedia/commons/3/3c/Flask_logo.svg)

## What is Python Flask and what does it do in the project:
Flask is a small web framework in Python, that is, a "skeleton" for web applications.
In the project, Flask does the following:

Creates the web server → `Opens e.g. http://0.0.0.0:5000/` to serve the pages.
Serves HTML pages → Such as `dashboard.html`, `phone_loc.html `(GPS broadcaster).
Connects WebSocket (via Socket.IO) → For live communication with JavaScript frontend.
Reads the video stream (OpenCV) → Gets image from camera/mobile and sends it to the browser.
Gets data from controller and sends commands to MQTT/ESP.
So:

Flask is the brain of the server that integrates UI + camera + controller + GPS + ESP via MQTT.

![pygame](https://www.pygame.org/docs/_static/pygame_tiny.png)

## What is Pygame and where is it used:

Pygame is a Python library for games and game controllers.
In the project, Pygame does:

Connects to a PS4 controller → Reads the sticks and buttons.
Converts input to numbers → Produces steering, throttle, brake, gear values.
Sends this data to the Flask server via WebSocket → To drive the car remotely.


## WebSocket

Web Socket is a protocol that allows real-time data exchange between a client (e.g. browser) and a server, without the need to refresh the page. It maintains a persistent connection where both sides can send or receive data at any time.
Where is it used in the project?
From the controller (PS4) to the server
From the server to the Dashboard (the page in the browser)
For GPS from the phone