# iotATM

iotATM is a paper wallet dispenser for the crypto-currency Iota, written in Python. It was previously known as iotaNOTE.

Tested on Python 3.7.0 in macOS Mojave (10.14.6) with CUPS and Ghostscript 9.21.

The script does the following, basically:
- Loads a seed containing iota tokens (the "bank").
- Picks random words from a few wordlists (containing a total of 117781 words) to form a seed of 81 trytes (characters).
- Makes a QR code out of the seed and puts them both in a PostScript file.
- Transfers a given amount of iota tokens from the "bank" seed to the first address of the new seed, using Pyota.
- Prints the note along with a receipt containing information about the transaction, link to the address in the tangle and a little graph.

To set up a virtual environment for iotATM and install the dependencies inside it, follow these steps:
1. ```$ git clone https://gitlab.com/johsoderi/iotatm.git``` Clone this repository.
2. ```$ cd iotatm``` cd into the new directory.
3. ```$ python3 -m venv iotATMvenv``` Create a virtual environment called 'iotATMvenv' (or whatever you like). A folder with the name is created.
4. ```$ . iotATMvenv/bin/activate``` Activate the venv. Anything you 'pip install' while it's active will end up in the 'iotATMvenv' folder.
5. ```$ pip install -r requirements.txt``` Install the dependencies inside the venv.

This way you don't have to clutter your main Python install with a bunch of modules you might never use again, just delete 'iotATMvenv' when you're done.

To make the script executable:
```$ chmod +x iotATM.py```

You can then call the script in two ways:

```./iotATM.py -i <iota amount>``` Print a note with the given amount of iota, and populate the receipt with info from the settings inside the script.

```./iotATM.py -f <path to file>``` Read payment info from a file[^1], subtract an optional fee, convert from given currency to iota using CoinGecko's API, and print.

[^1]: See [payment_example.txt](payment_example.txt)

Want to play around with iotATM/pyota, but don't have any iota tokens? Head on over to https://faucet.tanglebay.org/ and ask nicely (by pressing a button).

_**WARNING:** Please understand that this script is very insecure, so don't use it with any substantial amount of iota or you might lose it!
For starters, it requires you to have an iota holding seed in plain text, in a file readable by the script.
I'm not yet knowledgeable enough to really make this safe for real-life applications, and the script is (in its current form) intended only for handing out symbolic amounts at conventions/makerspaces as a gimmick._
