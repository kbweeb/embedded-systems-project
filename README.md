# GPS Fleet Tracker

A real-time GPS tracking system built during my placement at Mikrobot Academy. Phones running a PWA tracker stream their location over WebSockets to a Node.js server, which pushes live positions to a React and Leaflet dashboard. The repo also holds the signal-processing and hardware-side pieces: a VHDL FIR filter, an embedded C ring buffer, and a Python DSP toolkit.

Full write-up: [TECHNICAL_MANUAL.md](TECHNICAL_MANUAL.md)

## Live Demo

🌐 **[View Live Demo](https://embedded-systems-project.vercel.app)**

## Features

- 🗺️ **Real-time Map** - Interactive OpenStreetMap with live tracker positions
- 📍 **Multiple Trackers** - Track multiple vehicles/assets simultaneously
- 🛤️ **Trail History** - Visual path trails showing movement history
- 📊 **Fleet Overview** - Dashboard with active/idle/offline status
- 🎯 **Click to Select** - Click trackers on map or sidebar to focus
- ⏯️ **Play/Pause** - Control the simulation
- 📱 **Responsive** - Works on desktop and mobile

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **Maps**: Leaflet, React-Leaflet
- **Styling**: Custom CSS with CSS Variables
- **Deployment**: Vercel

## Embedded & DSP components

| Path | What it is |
|---|---|
| `vhdl/fir_filter.vhd` | A generic 8-tap low-pass FIR filter: a shift-register pipeline with fixed-point multiply-accumulate and a data-valid handshake |
| `c_embedded/circular_buffer.c` | A fixed-size ring buffer for real-time sample streams, using power-of-two masking instead of modulo |
| `python/dsp_filters.py` | Butterworth low/high/band-pass, a 50 Hz notch, moving-average, median and FIR filters, plus an adaptive LMS noise canceller |
| `python/fft_analyzer.py` | FFT and PSD analysis, heart rate and respiration rate from PPG signals, and spectral entropy |
| `python/signal_generator.py` | Synthetic PPG test signals with adjustable heart rate and noise |

## Project Structure

```
├── backend/                # Node.js + WebSocket server, PWA tracker in backend/tracker/
├── frontend/               # React application
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── data/          # GPS data utilities
│   │   ├── App.tsx        # Main app
│   │   └── index.css      # Styles
│   └── package.json
├── python/                 # Signal processing demos
├── c_embedded/            # Embedded C examples
└── vhdl/                  # VHDL examples
```

## Running Locally

```bash
cd frontend
npm install
npm run dev
```

## Deployment

The frontend is configured for Vercel deployment:
1. Connect repo to Vercel
2. Set root directory to `frontend`
3. Deploy!

## Skills Demonstrated

- React with TypeScript
- Real-time data visualization
- Map integration with Leaflet
- State management with hooks
- Responsive CSS design
- Digital filter design in VHDL (fixed-point, pipelined)
- Real-time data structures in C
- DSP with NumPy and SciPy (filtering, FFT)
