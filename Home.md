# Welcome to the wiki for melty's fork of llama-fs!

## Creating the virtual environment
```
cd {directory for the cloned repository}
```

```
python3 -m venv llamafs
```

## Setup
Start the Virtual ENVironment:

```
source llamafs/bin/activate
```

Install the python packages:

```
pip install -r requirements.txt
```

Run with fastapi:

```
fastapi dev server.py
```

## Start Ollama in a **new terminal window**
```
ollama serve
```

## Start the Node app in yet **another terminal window**
1) Change directory

```
cd electron-react-app
```

2) Install the app

```
npm install
```

3) Start the app

```
npm start --trace-warnings
```
