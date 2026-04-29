# mini-rag

This is a minimal implementation of the RAG model for question answaering

## Requirements
- Python 3.8 or later

### Install python using Miniconda

1) Download and install Miniconda from https://www.anaconda.com/docs/getting-started/miniconda/main
2) Create a new environment using the following command:
'''bash
$conda create -n mini-rag python=3.8
'''
3) Activate the environment:
'''bash
$conda activte mini-rag

### (Optional) Setup your command line for better usability
'''bash
$export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "
'''

##Installatio
## Install the required packages
'''bash
$ pip install -r requirements.txt
'''

### Setup the environment variables
'''bash
$cp .env.example .env
'''

set your environment variables in the '.env' file. like 'OPENAI_API_KEY' value.