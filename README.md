# 🌌 N-Body HPC Simulation Dashboard

A high-performance **N-Body Gravitational Simulation** that leverages **MPI, OpenMP, and CUDA** for parallel computing, along with a modern web-based dashboard for simulation control and visualization. This project demonstrates scalable high-performance computing techniques for simulating gravitational interactions among large numbers of particles.

## 🚀 Features

- Hybrid parallel programming using:
  - MPI (distributed memory)
  - OpenMP (shared memory)
  - CUDA (GPU acceleration)
- CPU-only fallback mode when CUDA is unavailable
- Real-time simulation dashboard
- Interactive web interface
- Performance monitoring (GFLOPS)
- Adaptive leapfrog integration
- Shared-memory tiled CUDA kernel
- Simulation logging and result generation
- Cross-platform Linux support

## 🛠️ Technologies Used

- C++
- CUDA
- MPI (OpenMPI)
- OpenMP
- Python
- Flask
- HTML5
- CSS3
- JavaScript
- Chart.js

## 📂 Project Structure

```
nbody2/
│
├── src/
│   └── nbody.cu              # Main simulation source
│
├── dashboard/
│   ├── index.html            # Dashboard UI
│   └── server.py             # Flask backend
│
├── scripts/
│   └── build.sh              # Build script
│
├── results/                  # Generated simulation results
│
└── SETUP.md                  # Installation guide
```

## ▶️ Installation

### Prerequisites

- Ubuntu 20.04 / 22.04 / 24.04
- NVIDIA CUDA Toolkit
- OpenMPI
- GCC / G++
- Python 3

Install dependencies:

```bash
sudo apt-get update

sudo apt-get install -y \
    openmpi-bin \
    libopenmpi-dev \
    build-essential \
    nvidia-cuda-toolkit \
    python3-pip

pip3 install flask flask-cors --break-system-packages
```

## ▶️ Build the Project

```bash
chmod +x scripts/build.sh
bash scripts/build.sh
```

Expected output:

```
[BUILD] ✓ SUCCESS
```

## ▶️ Run the Simulation

Example:

```bash
mpirun --allow-run-as-root -np 1 ./nbody 500 30 0.005 0
```

Parameters:

```
./nbody
<Number of Bodies>
<Simulation Steps>
<Time Step>
<GPU Device ID>
```

Example:

```bash
mpirun --allow-run-as-root -np 4 ./nbody 10000 500 0.001 0
```

## 🌐 Run the Dashboard

Start the backend:

```bash
python3 dashboard/server.py
```

Then open the dashboard in your browser.

The dashboard provides:

- Start/Stop simulation
- Live execution monitoring
- Performance metrics
- Simulation statistics
- Result visualization
- Log generation

## 💻 Key Functionalities

- Large-scale gravitational N-body simulation
- GPU-accelerated force calculations
- MPI-based distributed computation
- OpenMP multithreading
- Adaptive leapfrog integration
- Performance benchmarking
- Real-time dashboard visualization
- Automatic result logging

## ⚡ Parallel Computing Concepts

- Message Passing Interface (MPI)
- OpenMP Multithreading
- CUDA GPU Programming
- Shared Memory Optimization
- Parallel Force Computation
- Hybrid HPC Architecture
- Performance Optimization
- Load Distribution

## 📈 Performance

The optimized CUDA implementation uses:

- Shared-memory tiling
- Parallel force calculations
- Adaptive stepping
- Optimized memory access

Designed to achieve significantly higher performance than a naïve CPU implementation.

## 📖 Learning Outcomes

This project demonstrates:

- High Performance Computing (HPC)
- Parallel Programming
- GPU Computing
- Scientific Simulation
- Numerical Methods
- Performance Optimization
- Web-based Visualization
- Backend API Development

## ⚠️ Limitations

- Linux-focused build environment
- CUDA acceleration requires NVIDIA GPU
- Large simulations require significant memory
- Performance depends on available CPU cores and GPU resources

## 🔮 Future Enhancements

- Multi-GPU support
- 3D visualization using WebGL
- Live particle animation
- Docker deployment
- Cloud HPC integration
- Result export (CSV/JSON)
- Checkpoint and resume functionality
- Improved scheduling and load balancing

## 👨‍💻 Author

Developed as a **High Performance Computing (HPC)** project demonstrating hybrid parallel programming using **MPI, OpenMP, CUDA, and Flask**.

## 📄 License

This project is intended for educational and research purposes.

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub!
