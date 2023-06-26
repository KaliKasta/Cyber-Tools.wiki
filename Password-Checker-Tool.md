import requests

CommonPasswords = "https://raw.githubusercontent.com/danielmiessler/SecLists" \
                  "/master/Passwords/Common-Credentials/10-million-password-list-top-100.txt"


def fetch_Database():
    response = requests.get(CommonPasswords)
    if response.status_code == 200:
        return response.text
    else:
        print("Failed to fetch common passwords.")
        return ""


def is_Database(Prompt, Database):
    return Prompt in Database


Prompt = input("Enter a password to check: ")
Database = fetch_Database()

if is_Database(Prompt, Database):
    print("The password is commonly used.")
else:
    print("The password is not commonly used.")