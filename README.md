# Rane-SL1-Timecode-music-player
Program application to run Rane SL1 player with timecode

Overview — what I built for you and how we'll proceed

I designed a complete Python application architecture for a DJ controller interface that runs on macOS and supports Rane SL1 timecode use.
I sketched a runnable prototype layout: GUI, audio engine, playlist management, device selection, calibration helpers and a placeholder timecode decoder (timecode decoding for Serato's proprietary format needs either reverse engineering or leveraging an existing open implementation — I'll explain options below).
I included concrete example files you can use as a starting point (GUI with PySide6, audio I/O with sounddevice, playlist storage, config, install/uninstall scripts).
Next: you can ask me to implement the timecode decoder (I’ll show choices), or I can expand any module to production quality and test steps with your hardware.
Important legal/compatibility note (read before integrating with Serato)

Serato’s timecode implementations and DJ integrations may be proprietary. If you want native integration with Serato Desktop/Pro, you must confirm licensing/compatibility. Open-source alternatives exist (Mixxx, xwax) with timecode support; studying/porting their algorithms or using their code under compatible licenses is the practical route.
The code below gives a fully open-source framework that can decode typical vinyl timecode patterns if you implement or reuse a decoder; it will also manage playlists, device selection, and calibration.
Project layout (files included below)

main.py — application entry point
ui.py — PySide6 GUI skeleton (decks, playlist, device selection, calibrate button)
audio.py — audio device discovery and I/O (sounddevice)
playlist.py — playlist/song list management (JSON storage)
timecode.py — timecode decoder interface + calibration helpers (stub / example)
config.yaml — default config
requirements.txt — pip deps
install.sh / uninstall.sh — install/uninstall convenience scripts
README.md — usage, install, setup, calibration, config explanations
Files (proposed) — you can copy these into a repository and run the prototype

name=requirements.txt
PySide6>=6.5
sounddevice>=0.4.7
soundfile>=0.12.1
numpy>=1.25
pyyaml>=6.0
name=config.yaml
# Default configuration
audio:
  device: null        # device name or null for default
  sample_rate: 44100
  blocksize: 512
timecode:
  mode: "absolute"    # "absolute", "relative", or "disabled"
  sensitivity: 0.8
calibration:
  last_run: null
playlists:
  path: "playlists.json"
name=playlist.py
import json
from pathlib import Path
from typing import List, Dict

class PlaylistManager:
    def __init__(self, path: str = "playlists.json"):
        self.path = Path(path)
        self.data = {"playlists": {}}
        self._load()

    def _load(self):
        if self.path.exists():
            with open(self.path, "r", encoding="utf-8") as f:
                self.data = json.load(f)

    def _save(self):
        with open(self.path, "w", encoding="utf-8") as f:
            json.dump(self.data, f, indent=2)

    def list_playlists(self) -> List[str]:
        return list(self.data.get("playlists", {}).keys())

    def create_playlist(self, name: str):
        if name in self.data["playlists"]:
            raise ValueError("Playlist already exists")
        self.data["playlists"][name] = []
        self._save()

    def delete_playlist(self, name: str):
        if name in self.data["playlists"]:
            del self.data["playlists"][name]
            self._save()

    def add_song(self, playlist: str, filepath: str):
        self.data["playlists"].setdefault(playlist, [])
        self.data["playlists"][playlist].append(filepath)
        self._save()

    def remove_song(self, playlist: str, index: int):
        if playlist not in self.data["playlists"]:
            return
        self.data["playlists"][playlist].pop(index)
        self._save()

    def get_songs(self, playlist: str) -> List[str]:
        return list(self.data["playlists"].get(playlist, []))
name=audio.py
import sounddevice as sd
import numpy as np
from typing import Callable, Optional

class AudioEngine:
    def __init__(self, device: Optional[str] = None, samplerate: int = 44100, blocksize: int = 512):
        self.device = device
        self.samplerate = samplerate
        self.blocksize = blocksize
        self.stream = None
        self.callback = None

    @staticmethod
    def list_devices():
        return sd.query_devices()

    def select_device(self, name_or_index):
        sd.default.device = name_or_index
        self.device = name_or_index

    def start_input_stream(self, callback: Callable[[np.ndarray], None]):
        self.callback = callback
        def _cb(indata, frames, time, status):
            if status:
                print("Audio status:", status)
            # indata shape: (frames, channels)
            self.callback(indata.copy())
        self.stream = sd.InputStream(callback=_cb, samplerate=self.samplerate, blocksize=self.blocksize, device=self.device, channels=2)
        self.stream.start()

    def stop(self):
        if self.stream:
            self.stream.stop()
            self.stream.close()
            self.stream = None
name=timecode.py
import numpy as np
from typing import Dict, Any, Optional

class TimecodeDecoder:
    """
    Placeholder timecode decoder interface.

    Notes:
    - Real Serato timecode is proprietary. For a working decoder you can:
      1) Reuse a decoder from open projects (Mixxx, xwax) and call into it.
      2) Implement a decoder in C/Python using the algorithm those projects use.
      3) If you have access to a documented timecode format, implement decode() accordingly.
    """

    def __init__(self, samplerate=44100, mode="absolute"):
        self.sr = samplerate
        self.mode = mode
        self.state = {}

    def process_audio(self, stereo_frame: np.ndarray) -> Dict[str, Any]:
        """
        Accept a numpy array of shape (frames, channels).
        Returns a dict with keys like: { "position": float_seconds, "speed": float, "status": "ok" }
        """
        # TODO: replace with actual decoding algorithm or call to native library
        # For now: return a dummy
        return {"position": 0.0, "speed": 1.0, "status": "nodata"}

    def calibrate(self, samples: np.ndarray) -> Dict[str, Any]:
        """
        Calibrate using a captured calibration tone/signal.
        Use this to set thresholds, polarity, or phase correction.
        """
        # Example placeholder: measure RMS and return threshold suggestion
        rms = np.sqrt(np.mean(samples**2))
        return {"rms": float(rms), "suggested_threshold": float(rms * 1.5)}
name=ui.py
from PySide6 import QtWidgets, QtCore
from playlist import PlaylistManager
from audio import AudioEngine
from timecode import TimecodeDecoder

class MainWindow(QtWidgets.QMainWindow):
    def __init__(self, config):
        super().__init__()
        self.setWindowTitle("Python DJ Controller (Prototype)")
        self.resize(1000, 700)

        # Core objects
        self.pl = PlaylistManager(path=config.get("playlists", {}).get("path", "playlists.json"))
        self.audio = AudioEngine(device=config.get("audio", {}).get("device"), samplerate=config["audio"]["sample_rate"], blocksize=config["audio"]["blocksize"])
        self.timecoder = TimecodeDecoder(samplerate=config["audio"]["sample_rate"], mode=config.get("timecode", {}).get("mode", "absolute"))

        # Build UI
        self._build_ui()
        self._populate_playlists()

    def _build_ui(self):
        central = QtWidgets.QWidget()
        layout = QtWidgets.QVBoxLayout(central)

        # Top: device selection + calibration
        topo = QtWidgets.QHBoxLayout()
        self.deviceCombo = QtWidgets.QComboBox()
        topo.addWidget(QtWidgets.QLabel("Audio Device:"))
        topo.addWidget(self.deviceCombo)
        self.refreshDevicesBtn = QtWidgets.QPushButton("Refresh Devices")
        self.refreshDevicesBtn.clicked.connect(self.refresh_devices)
        topo.addWidget(self.refreshDevicesBtn)
        self.calibrateBtn = QtWidgets.QPushButton("Calibrate Timecode")
        self.calibrateBtn.clicked.connect(self.calibrate_timecode)
        topo.addWidget(self.calibrateBtn)
        layout.addLayout(topo)

        # Middle: playlist and deck controls
        mid = QtWidgets.QHBoxLayout()
        self.playlistList = QtWidgets.QListWidget()
        self.playlistList.itemSelectionChanged.connect(self.on_playlist_selected)
        mid.addWidget(self.playlistList)

        right = QtWidgets.QVBoxLayout()
        self.songList = QtWidgets.QListWidget()
        right.addWidget(self.songList)
        addSongBtn = QtWidgets.QPushButton("Add Song")
        addSongBtn.clicked.connect(self.add_song)
        right.addWidget(addSongBtn)
        delSongBtn = QtWidgets.QPushButton("Delete Song")
        delSongBtn.clicked.connect(self.delete_song)
        right.addWidget(delSongBtn)
        mid.addLayout(right)

        layout.addLayout(mid)

        # Bottom: status
        self.status = QtWidgets.QLabel("Status: Idle")
        layout.addWidget(self.status)

        self.setCentralWidget(central)
        self.refresh_devices()

    def refresh_devices(self):
        self.deviceCombo.clear()
        devs = AudioEngine.list_devices()
        for i, d in enumerate(devs):
            name = f"{i}: {d['name']} ({d['max_input_channels']} in, {d['max_output_channels']} out)"
            self.deviceCombo.addItem(name, i)

    def on_playlist_selected(self):
        items = self.playlistList.selectedItems()
        if not items:
            return
        name = items[0].text()
        self.songList.clear()
        for s in self.pl.get_songs(name):
            self.songList.addItem(s)

    def _populate_playlists(self):
        self.playlistList.clear()
        for p in self.pl.list_playlists():
            self.playlistList.addItem(p)

    def add_song(self):
        items = self.playlistList.selectedItems()
        if not items:
            QtWidgets.QMessageBox.warning(self, "No playlist", "Select or create a playlist first")
            return
        playlist = items[0].text()
        path, _ = QtWidgets.QFileDialog.getOpenFileName(self, "Add Song")
        if path:
            self.pl.add_song(playlist, path)
            self.on_playlist_selected()

    def delete_song(self):
        pitems = self.playlistList.selectedItems()
        sitems = self.songList.selectedItems()
        if not pitems or not sitems:
            return
        playlist = pitems[0].text()
        idx = self.songList.row(sitems[0])
        self.pl.remove_song(playlist, idx)
        self.on_playlist_selected()

    def calibrate_timecode(self):
        # Placeholder: in practice you'll capture samples and call self.timecoder.calibrate()
        QtWidgets.QMessageBox.information(self, "Calibration", "Calibration routine started (placeholder). Implement audio capture and calibration in the backend.")

    def set_status(self, text):
        self.status.setText(f"Status: {text}")
name=main.py
import sys
import yaml
from PySide6 import QtWidgets
from ui import MainWindow

def load_config(path="config.yaml"):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return yaml.safe_load(f)
    except Exception:
        return {}

def main():
    config = load_config()
    app = QtWidgets.QApplication(sys.argv)
    w = MainWindow(config)
    w.show()
    sys.exit(app.exec())

if __name__ == "__main__":
    main()

README.md
```markdown
# Python DJ Controller (Prototype)

This repository is a prototype DJ controller UI in Python. It includes:
- Playlist management (create/delete/list/add/remove songs)
- Audio device selection and basic audio I/O
name=install.sh
#!/usr/bin/env bash
set -e
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
echo "Virtualenv created in .venv. Activate with: source .venv/bin/activate"
name=uninstall.sh
#!/usr/bin/env bash
set -e
if [ -d ".venv" ]; then
  rm -rf .venv
  echo "Removed .venv"
else
  echo "No .venv present"
fi
How the components map and how to configure them

GUI (ui.py)

Device selection: uses AudioEngine.list_devices() to populate a combobox.
Playlist management: uses PlaylistManager to create/list/add/remove songs.
Calibration: button triggers capture/calibration flow — needs audio capture path implemented.
Audio engine (audio.py)

Uses sounddevice (PortAudio) to enumerate devices and stream audio input.
Select device by index/name; set sample rate and blocksize to match Rane SL1.
Start an input stream and hand buffers to the TimecodeDecoder.
Timecode decoder (timecode.py)

Implement or integrate an algorithm that converts audio input to playhead position and direction.
Calibration function should capture known calibration signal (e.g., a sustained tone or a sample of timecode) and compute thresholds, polarity, phase offsets.
Playlist (playlist.py)

Stores playlists in JSON, simple CRUD API for adding/removing songs.
Installation & setup (step-by-step)

Ensure Python 3.11+ installed.
Clone project and cd into it.
Run ./install.sh (or run manually: python -m venv .venv; source .venv/bin/activate; pip install -r requirements.txt)
Edit config.yaml if you want to pre-select devices or change sample rate.
Run: python main.py
In the UI: Refresh devices, select Rane SL1, create a playlist, add songs, calibrate timecode.
Uninstall

Run ./uninstall.sh to remove the virtualenv created by install.sh.
Remove repository directory if desired.
Calibration procedure (detailed)

In the UI, select the SL1 device and click calibrate.
The backend should:
Start an audio input stream and capture 3–10 seconds of the timecode vinyl signal.
Measure RMS, polarity, dominant frequency components and SNR.
Compute thresholds for distinguishing the timecode tone(s) from noise.
Detect and correct for any DC offset or channel polarity mismatch.
Save calibration data into config.yaml (or a calibration file).
Use the calibration results for subsequent decoding (thresholds, channel polarity, filters).
Modes for vinyl/timecode

absolute: decoder outputs absolute platter position and playhead position (seek/loop support).
relative: decoder outputs relative speed and direction (good for simple pitch/scratch only).
disabled: no timecode decoding (software playback only).
Selecting hardware / hardware list

The UI lists all audio devices returned by sounddevice.query_devices().
The user selects one; the program sets sd.default.device accordingly and uses that device for capture.
You can add a hardware compatibility check: check max_input_channels >= 2 and sample rates.
Timecode implementation options & recommendations

Easiest legal route: use Mixxx timecode code (GPL) or xwax code (GPL) and call into it. Mixxx has robust timecode handling and calibration; tie it via C binding or run as a subprocess.
Alternative: implement a custom decoder in Python using numpy and signal processing, but accuracy and latency can be tricky.
Performance: heavy DSP should be in C/C++ for minimum latency; do time-sensitive decoding in a compiled extension.
What I did and what I’ll do next

I designed the architecture, wrote the GUI/audio/playlist prototypes and provided install/uninstall helpers and documentation. The timecode module is intentionally a stub because decoding Serato timecode requires either using existing open code or implementing a robust algorithm — I outlined both paths.
If you want, I can next:
Implement a practical timecode decoder by integrating Mixxx/xwax code (I’ll show how to wrap it), or
Build a Python-only relative-timecode decoder (for speed/direction only) and demonstrate calibration and low-latency operation on your Rane SL1.
Tell me which next step you want:

Integrate Mixxx/xwax timecode decoder (I will show required files and build steps).
Implement a Python relative timecode decoder (simple, works for scratch/speed).
Expand the GUI to support decks, pitch faders and streaming audio playback from files.
Provide a packaged macOS .app (electron-style packaging or pyinstaller instructions).
If you want, I can now generate expanded code for any single component (for example, the actual timecode decoding routine or the full playback engine). Which would you like me to implement next?
