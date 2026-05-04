# Semantic Search Engine (Python + Flask)

## Overview

This is a simple semantic search engine built using Python and Flask. It demonstrates the basic principles of retrieval systems used in modern AI.

## Features

* Text chunking
* Term-frequency embedding
* Cosine similarity search
* Web-based UI
* Top-k ranked results

## Requirements

* Python 3.x
* Flask

## Installation

Install Flask:
pip install flask

## Run the App

python app.py

Then open:
http://127.0.0.1:5000

## How It Works

1. Input text is split into chunks.
2. Each chunk is converted into a vector.
3. Query is embedded similarly.
4. Cosine similarity ranks relevant chunks.

## Limitations

* Not true semantic embeddings (uses simple word frequency)
* No persistent storage
* No PDF support

## Future Improvements

* Add real embeddings (OpenAI / sentence-transformers)
* Add PDF upload
* Add RAG answer generation

## Purpose

This project helps understand:

* Vector search
* Retrieval systems
* Core ideas behind AI search engines
