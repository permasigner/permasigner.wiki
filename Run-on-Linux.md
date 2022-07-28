1. Open a terminal using Ctrl + Shift + T on most Linux distros
2. Clone this repository with `git clone https://github.com/itsnebulalol/permasigner && cd permasigner`
    - If this fails, install git with your package manager of choice; ex. `sudo apt install git`.
3. Install all requirements with `pip install poetry && poetry install -E scp` or `pip3 install poetry && poetry install -E scp`
    - If this fails, install python3 with your package manager of choice; ex. `sudo apt install python3`.
4. [OPTIONAL] If you have extra entitlements, add them in `data/entitlements.xml`
    - If not sure, keep it how it is.
5. Run the script with `poetry run python3 main.py`
    - If you get an error that curl isn't found, install it with your package manager of choice; ex. `sudo apt install curl`.
6. Install the newly created deb file on your iDevice
    - You can use something like Dropbox or Mega; advanced users can use `openssh-sftp-server` from Procursus.
7. Reboot to stock, the app will still work!