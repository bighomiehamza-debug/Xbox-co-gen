import os
import random
import string
import requests

# Credentials come from environment variables (set as GitHub Secrets),
# never hardcoded here.
BOT_TOKEN = os.environ["TELEGRAM_BOT_TOKEN"]
CHAT_ID = os.environ["TELEGRAM_CHAT_ID"]

# How many codes to generate each run
BATCH_SIZE = int(os.environ.get("BATCH_SIZE", "20"))

UPPER_ALNUM = string.ascii_uppercase + string.digits


def make_code():
    groups = ["".join(random.choices(UPPER_ALNUM, k=5)) for _ in range(5)]
    return "-".join(groups)


def send_to_telegram(text):
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    resp = requests.post(url, json={"chat_id": CHAT_ID, "text": text})
    resp.raise_for_status()
    data = resp.json()
    if not data.get("ok"):
        raise RuntimeError(f"Telegram error: {data}")


def main():
    codes = [make_code() for _ in range(BATCH_SIZE)]
    message = "\n".join(codes)
    send_to_telegram(message)
    print(f"Sent {len(codes)} codes to Telegram.")


if __name__ == "__main__":
    main()
