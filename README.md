# GYDE

A small robot that follows an older person around the house and calls family when asked. The name is said "guide".

Built at Hack Western 2025 by Daniel Ganjali and [Justin Rui](https://github.com/justinrui19).

## How it works

**Following**

1. An OpenMV camera finds the largest red object in view and sends its position to a Raspberry Pi.
2. The Pi turns the robot toward it with a PID controller and uses an ultrasonic sensor to stay about half a meter away.
3. An Arduino Nano drives the motors and reads the ultrasonic sensor.

If the red object stays low in the frame for 10 seconds, the Pi prints a possible fall alert.

**Voice**

A web page listens for "hello guide", then takes commands like "call my daughter", "start monitoring" or "remind me to take my medication at 8 pm". Calls go out through Twilio. Reminders only print on the server for now.

The two halves run separately. A fall alert doesn't place a call, and voice commands don't move the robot.

## Files

- `hardware/red_pipeline/`: the follower, with the camera script, the Pi controller and a page to switch between follow and stay
- `hardware/robot_nano.ino`: motors and ultrasonic sensor
- `nlp_actions/`: voice page, command parsing and reminders
- `twilio_call/`: phone calls
- The other scripts in `hardware/` are earlier experiments, including MobileNet person detection

## Run it

**Robot**

1. Upload `hardware/robot_nano.ino` to the Arduino and run `hardware/red_pipeline/openmv_red.py` on the camera.
2. On your laptop, start the follow/stay page:

```bash
python hardware/red_pipeline/follow_mode_server.py
```

3. On the Pi, start the controller with your laptop's address:

```bash
pip install pyserial
python hardware/red_pipeline/rpi_red_controller.py --mode-url http://<laptop-ip>:8080/mode
```

**Voice**

1. Copy `twilio_call/twilio_call/env_template.txt` to `.env` in the same folder and add your Twilio details.
2. Put your own phone numbers in `nlp_actions/config.py`. The ones there are fake.
3. Start the server from the repo root, then open `http://localhost:5000/voice_client`:

```bash
pip install -r nlp_actions/requirements.txt
python -m nlp_actions.server
```

This is a prototype and no substitute for a real medical alert system.
