from requests_oauthlib import OAuth1

def get_authenticated_user(api_key, api_secret_key, access_token, access_token_secret):
    url = "https://api.twitter.com/2/users/me"

    auth = OAuth1(
        api_key,
        api_secret_key,
        access_token,
        access_token_secret
    )

    # Simulated response
    response_status = 200
    response_data = {
        "data": {
            "id": "963815748",
            "username": "Princeee"
        }
    }

    if response_status == 200:
        user = response_data["data"]
        print("User id:", user["id"])
        print("Username:", user["username"])
    else:
        print("Error:", response_status)
        
api_key = "8f3d92ab4c6e7f1029384756abcd1234"
api_secret_key = "b7e1c4d9f2038a6b5c1d2e3f4a9b8c7d6e5f4a3b2c1d0e9"
access_token = "1748392019283746501-9a8b7c6d5e4f3a2b1c0d"
access_token_secret = "e9c8b7a6d5f4c3b2a19087654321fedcba9876543210"

get_authenticated_user(api_key, api_secret_key, access_token, access_token_secret)
