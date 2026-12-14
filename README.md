# Character-Level Name Generator

A Streamlit demo that generates name-like text from a supplied prefix using a character-level TensorFlow/Keras SimpleRNN trained on `names.txt`.

## Run

Install the dependencies listed in `requirements.txt`, then start the app:

```bash
pip install -r requirements.txt
streamlit run app.py
```

The app expects its trained model and tokenizer artifacts in the repository. To regenerate them from `names.txt`, run:

```bash
python train.py
```

Generated strings are experimental and may not be valid names.
