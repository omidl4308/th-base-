# th-base-
import requests
import pandas as pd
from config import ETHERSCAN_API_KEY, NETWORK


def get_transactions(wallet):

    params = {
        "module": "account",
        "action": "txlist",
        "address": wallet,
        "startblock": 0,
        "endblock": 99999999,
        "sort": "asc",
        "apikey": ETHERSCAN_API_KEY
    }

    response = requests.get(
        NETWORK,
        params=params
    )

    data = response.json()

    if data["status"] == "1":
        return data["result"]

    return []


def analyze_wallet(wallet):

    txs = get_transactions(wallet)

    total_volume = 0
    count = len(txs)

    for tx in txs:

        value = int(tx["value"]) / 10**18
        total_volume += value


    return {
        "wallet": wallet,
        "transactions": count,
        "volume_ETH": round(total_volume,4)
    }



def main():

    with open("wallets.txt") as f:
        wallets = [
            x.strip()
            for x in f.readlines()
            if x.strip()
        ]


    results=[]

    for wallet in wallets:

        print(
            "Scanning:",
            wallet
        )

        results.append(
            analyze_wallet(wallet)
        )


    df = pd.DataFrame(results)

    df = df.sort_values(
        by="volume_ETH",
        ascending=False
    )


    df.to_csv(
        "result.csv",
        index=False
    )


    print(
        "\nFinished!"
    )

    print(df)



if __name__=="__main__":
    main()
