## Clone this project (optional)

```
git clone git@github.com:mnishiguchi/masa_yelp.git
cd masa_yelp
bundle install
touch .env
```

#### Get Yelp API key
- https://www.yelp.com/developers/documentation/v3
- Get your Client ID and Client Secret on Yelp Fusion dashboard

#### Set Yelp API key to ENV
- development: Add your Client ID and Client Secret to `.env` file.
- production: Set your Client ID and Client Secret to `YELP_API_KEY` and `YELP_API_SECRET` environment variables respectively.
