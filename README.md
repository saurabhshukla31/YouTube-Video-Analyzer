# YouTube Video Analyzer

## Local setup

Install the dependencies:

```sh
python -m pip install -r requirements.txt
````

Set `GEMINI_API_KEY` in your environment using a newly generated Gemini API key, or configure it in your private Streamlit Secrets file (`.streamlit/secrets.toml`):

```toml
GEMINI_API_KEY = "YOUR_NEW_KEY"
```

Never commit your real API key or this secrets file. For Streamlit Community Cloud, add the setting through the app's private Secrets configuration instead. Then run:

```sh
streamlit run app.py
```

Any Gemini key that was previously committed must be revoked or rotated in Google AI Studio; removing a secret from the current source does not remove it from old commits.
