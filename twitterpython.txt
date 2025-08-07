import tweepy

client = tweepy.Client(
    consumer_key="YOUR_API_KEY",
    consumer_secret="YOUR_API_SECRET",
    access_token="NEW_ACCESS_TOKEN",
    access_token_secret="NEW_ACCESS_TOKEN_SECRET"
)

response = client.create_tweet(text="Tweeting with correct permissions! ✅")
print("Tweet ID:", response.data['id'])
