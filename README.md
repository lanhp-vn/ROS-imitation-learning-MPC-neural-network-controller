# Robot Motion Control with MPC and Neural Network Imitation Learning

## Project Overview
This project demonstrates imitation learning applied to robot motion control in simulation. A Model Predictive Controller (MPC) drives a differential-drive robot along a sinusoidal path, data is collected, and a neural network is trained to mimic the MPC's behavior.

## Key Simulation Parameters and Results

### System Configuration
- **Sampling Time (Ts)**: 0.033 seconds (30.3 Hz)
- **MPC Training Duration**: 10,000 seconds
- **NN Test Duration**: 33 seconds
- **Initial Robot Pose**: [1.1, 0.8, 0] (x, y, theta)

### Reference Trajectory (Lissajous Curve)
- **X-component**: xRef = 1.1 + 0.7 * sin(freq * t)
- **Y-component**: yRef = 0.9 + 0.7 * sin(2 * freq * t)
- **Frequency**: freq = 2π/30 rad/s

### MPC Controller Parameters
- **Prediction Horizon**: 4 steps
- **Velocity Limits**: 
  - Maximum linear velocity (vMAX): 1 m/s
  - Maximum angular velocity (wMAX): 15 rad/s
- **Weighting Matrices**:
  - Qt: diag([40, 40, 0.1] × 4) for state penalties
  - Rt: diag([0.001, 0.001] × 4) for control penalties
- **Reference Tracking Parameter**: ar = 0.65
- **Noise Level**: 0.00 (deterministic simulation)

### Neural Network Architecture
- **Input Layer**: 3 neurons (robot pose: x, y, theta)
- **Hidden Layers**: 
  - Layer 1: 128 neurons (ReLU activation)
  - Layer 2: 128 neurons (ReLU activation)
  - Layer 3: 64 neurons (ReLU activation)
  - Layer 4: 32 neurons (ReLU activation)
- **Output Layer**: 2 neurons (linear velocity, angular velocity)
- **Total Parameters**: ~50,000 parameters

### Training Configuration
- **Optimizer**: Adam with learning rate = 0.0005
- **Loss Function**: Mean Squared Error (MSE)
- **Training Epochs**: Up to 50 epochs
- **Early Stopping**: Patience = 10 epochs
- **Batch Size**: 32
- **Data Split**: 80% training, 20% testing
- **Validation Split**: 20% of training data

### Performance Metrics

#### Dataset Size
- **Total Data Points Collected**: ~303,030 state-control pairs (10,000 seconds ÷ 0.033 seconds)
- **Training Samples**: ~242,424 pairs (80% of total)
- **Testing Samples**: ~60,606 pairs (20% of total)

#### Model Training Results
Based on the loss plot (Figure 2):
- **Initial Training Loss**: ~0.0025
- **Final Training Loss**: ~0.0005
- **Final Validation Loss**: ~0.0001
- **Training Convergence**: Achieved around epoch 20
- **Loss Reduction**: ~5x improvement from initial to final

#### Trajectory Tracking Performance
From visual analysis of trajectory plots:
- **MPC Trajectory**: Near-perfect tracking of reference Lissajous curve
- **NN Trajectory**: Successfully approximates MPC behavior with minor discrepancies
- **Trajectory Bounds**: X-axis [0.4, 1.8], Y-axis [0.2, 1.6]

### Model Output
- **Saved Model**: `trained_model_MPC.h5` (~200KB file size)
- **Model Format**: Keras/TensorFlow format
- **Inference Speed**: Real-time capable (single forward pass vs. complex MPC optimization)

### Key Findings
1. **Successful Imitation**: The neural network successfully learned to approximate the MPC's control strategy
2. **Training Efficiency**: Model converged in ~20 epochs with early stopping preventing overfitting
3. **Trajectory Quality**: NN controller maintains similar trajectory shape to MPC with acceptable tracking accuracy
4. **Computational Advantage**: NN provides real-time control with single forward pass vs. iterative MPC optimization
5. **Data Efficiency**: ~300k training samples provided sufficient coverage for the control space

## Files Description
- `MAIN.ipynb`: Complete implementation with MPC simulation, data collection, NN training, and testing
- `trained_model_MPC.h5`: Trained neural network model (ready for deployment)
- `READMORE.pdf`: Detailed project documentation, methodology and results