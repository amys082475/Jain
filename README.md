# Jain Project

This project is a demonstration of how to use the `google-generativeai` Python library to generate text.

## 1. Installation

First, you need to install the library using pip:

```bash
pip install google-generativeai

import google.generativeai as genai
import os

# --- 1. Initialize the client ---
# Configure the client with the API key from your environment variables
try:
    genai.configure(api_key=os.environ["GOOGLE_API_KEY"])
except KeyError:
    print("Error: GOOGLE_API_KEY environment variable not set.")
    exit()

# --- 2. Define the prompt ---
# Create the model
model = genai.GenerativeModel('gemini-pro')

prompt = "Write a short story about a brave knight who saves a village from a dragon. The story should include a plot twist and a moral lesson."

# --- 3. Generate the response ---
response = model.generate_content(prompt)

# --- 4. Print the response ---
try:
    print(response.text)
except Exception as e:
    print(f"An error occurred: {e}")
    print("\nFull response object:")
    print(response)

Okay, let's start fresh. No problem.
We'll do this in two simple steps:
 * Make the README.md file perfect.
 * Create the new NLP_Notes.md file.
Step 1: Fix README.md
Go to your README.md file in GitHub. Delete everything currently in the editor and paste in only the following text.
# Jain Project

This project is a demonstration of how to use the `google-generativeai` Python library to generate text.

## 1. Installation

First, you need to install the library using pip:

```bash
pip install google-generativeai

2. Example Usage
Below is a complete Python script to set up the client, send a prompt, and print the response.
Important: This code looks for your API key in your system's environment variables. It's much safer than pasting your key directly into the code.
You can set this in your terminal like this:
export GOOGLE_API_KEY='YOUR_API_KEY'
import google.generativeai as genai
import os

# --- 1. Initialize the client ---
# Configure the client with the API key from your environment variables
try:
    genai.configure(api_key=os.environ["GOOGLE_API_KEY"])
except KeyError:
    print("Error: GOOGLE_API_KEY environment variable not set.")
    exit()

# --- 2. Define the prompt ---
# Create the model
model = genai.GenerativeModel('gemini-pro')

prompt = "Write a short story about a brave knight who saves a village from a dragon. The story should include a plot twist and a moral lesson."

# --- 3. Generate the response ---
response = model.generate_content(prompt)

# --- 4. Print the response ---
try:
    print(response.text)
except Exception as e:
    print(f"An error occurred: {e}")
    print("\nFull response object:")
    print(response)



---

After you've pasted that in, save it by clicking the green **"Commit changes..."** button.

Let me know when you've done that, and then we'll move on to Step 2 and create the new file for your notes.

Okay, let's start fresh. No problem.
We'll do this in two simple steps:
 * Make the README.md file perfect.
 * Create the new NLP_Notes.md file.
Step 1: Fix README.md
Go to your README.md file in GitHub. Delete everything currently in the editor and paste in only the following text.
# Jain Project

This project is a demonstration of how to use the `google-generativeai` Python library to generate text.

## 1. Installation

First, you need to install the library using pip:

```bash
pip install google-generativeai

2. Example Usage
Below is a complete Python script to set up the client, send a prompt, and print the response.
Important: This code looks for your API key in your system's environment variables. It's much safer than pasting your key directly into the code.
You can set this in your terminal like this:
export GOOGLE_API_KEY='YOUR_API_KEY'
import google.generativeai as genai
import os

# --- 1. Initialize the client ---
# Configure the client with the API key from your environment variables
try:
    genai.configure(api_key=os.environ["GOOGLE_API_KEY"])
except KeyError:
    print("Error: GOOGLE_API_KEY environment variable not set.")
    exit()

# --- 2. Define the prompt ---
# Create the model
model = genai.GenerativeModel('gemini-pro')

prompt = "Write a short story about a brave knight who saves a village from a dragon. The story should include a plot twist and a moral lesson."

# --- 3. Generate the response ---
response = model.generate_content(prompt)

# --- 4. Print the response ---
try:
    print(response.text)
except Exception as e:
    print(f"An error occurred: {e}")
    print("\nFull response object:")
    print(response)



---

After you've pasted that in, save it by clicking the green **"Commit changes..."** button.

Let me know when you've done that, and then we'll move on to Step 2 and create the new file for your notes.

