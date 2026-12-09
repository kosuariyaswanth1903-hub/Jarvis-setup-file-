# 🤖 YASH-JARVIS — Installation Guide

## 🚀 Install JARVIS on Your Windows Desktop

Follow these instructions to download, install, and run your own YASH-JARVIS assistant.

### 1. System Requirements

- Windows 10 or Windows 11
- Python 3.13
- Internet connection for downloading dependencies
- Microphone and speakers
- Sufficient storage for the project and dependencies

### 2. Download the Project

1. Visit the [YASH-JARVIS GitHub Repository](https://github.com/kosuariyaswanth1903-hub/Jarvis-setup-file-).
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file.
5. Open the extracted `Jarvis-setup-file--main` folder.

**Important:** Do not run the project directly from inside the ZIP file.

### 3. Open Command Prompt

1. Open the extracted project folder.
2. Click the File Explorer address bar.
3. Type `cmd` and press Enter.

### 4. Create a Virtual Environment

Run:

```cmd
py -m venv .venv
```

Activate it:

```cmd
.venv\Scripts\activate
```

You should see `(.venv)` at the beginning of your terminal prompt.

### 5. Install Dependencies

If the project contains `requirements.txt`, run:

```cmd
python -m pip install -r requirements.txt
```

For the NumPy version tested with this setup, run:

```cmd
python -m pip install numpy==2.2.6
```

### 6. Launch YASH-JARVIS

Run:

```cmd
python main.py
```

Wait for the application window to open.

### 7. Start Interacting

Once JARVIS launches:

- Try voice interaction.
- Explore the AI interface.
- Test the available commands.
- Explore the system monitor.
- Try the file upload and command input panels.

### 🔄 Launch JARVIS After Restarting Your Computer

You do not need to reinstall the dependencies every time.

1. Open the project folder.
2. Open Command Prompt.
3. Activate the environment:

```cmd
.venv\Scripts\activate
```

4. Launch JARVIS:

```cmd
python main.py
```
## 🎬 Project Demo

Watch Yash's Jarvis in action!

[▶ Watch Demo Video](https://drive.google.com/file/d/1cIaR6sA7WLiAknpIAvwd8h8ver3gSKw9/view)

### 🎯 Welcome to YASH-JARVIS!

Your own desktop AI assistant.

**Think it. Say it. Done.** ♾️
