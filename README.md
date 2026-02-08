# Drink Water Reminder

A simple Python application that sends you periodic notifications reminding you to drink water and stay hydrated.

## Features

- **Desktop Notifications**: Displays system notifications at regular intervals
- **Configurable Intervals**: Set reminders to trigger every hour (default)
- **Console Logging**: Prints reminder messages to the console
- **Cross-platform**: Works on Windows, macOS, and Linux

## Requirements

- Python 3.6+
- `plyer` library

## Installation

1. Clone or download this project
2. Install the required dependency:
   ```bash
   pip install plyer
   ```

## Usage

Run the application:
```bash
python main.py
```

The program will:
- Display a desktop notification titled "Drinking Water Reminder"
- Show the message "Please sip some water !"
- Repeat every hour (3600 seconds)
- Print a reminder message to the console

To stop the reminder, press `Ctrl+C` in the terminal.

## How It Works

The script uses an infinite loop that:
1. Prints a reminder message to the console
2. Triggers a desktop notification using the `plyer` library
3. Waits for 60 minutes (3600 seconds) before showing the next reminder

## Customization

You can modify the reminder interval by changing the `time.sleep()` parameter in `main.py`:

```python
time.sleep(60*60)  # Change this to adjust the interval
```

Examples:
- `time.sleep(30*60)` - Reminder every 30 minutes
- `time.sleep(15*60)` - Reminder every 15 minutes
- `time.sleep(2*60*60)` - Reminder every 2 hours

You can also customize the notification title and message:

```python
notification.notify(title="Your Custom Title",
                    message="Your custom message")
```

## License

This project is open source and available for personal use.
