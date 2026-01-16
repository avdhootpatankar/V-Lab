# V-Lab: Virtual Titration Laboratory

A web-based interactive titration laboratory simulator built with React, TypeScript, and Tailwind CSS.

## 📋 Overview

V-Lab is an educational web application that simulates acid-base titration experiments. Users can interact with a virtual burette, control flow rates, adjust chemical concentrations, and observe pH changes in real-time with visual feedback.

## ✨ Features

- **Interactive Burette Control**: Real-time burette knob simulation with rotation-based volume dispensing
- **Real-time pH Calculation**: Dynamic pH calculations based on HCl-NaOH titration chemistry
- **Visual Feedback**: Animated liquid flow (drops vs. streams) and progress indicators
- **Statistics Tracking**: Track titration data including equivalence point and accuracy
- **Serial Port Communication**: (Optional) Connect to Arduino with hardware sensors for real-time data
- **Arduino Integration**: Support for ultrasonic sensor and MPU6050 IMU measurements
- **Responsive Design**: Works seamlessly on desktop and tablet devices
- **Settings Panel**: Adjust initial concentrations and calibration parameters

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ and npm/yarn/pnpm
- Modern web browser with WebGL support

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linting
npm run lint
```

The app will be available at `http://localhost:5173` (default Vite port).

## 🛠️ Tech Stack

- **Frontend Framework**: React 18
- **Language**: TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **Icons**: Lucide React
- **Linting**: ESLint

## 📁 Project Structure

```
src/
├── App.tsx          # Main application component with titration logic
├── main.tsx         # React DOM entry point
├── index.css        # Global styles and Tailwind imports
└── vite-env.d.ts    # Vite environment type definitions

public/             # Static assets
```

## 🤖 Hardware Integration (Arduino)

The application supports optional hardware integration via Arduino with the following sensors:

### Supported Sensors

#### 1. **Ultrasonic Sensor (HC-SR04)**

- **Purpose**: Simulates pinching of the lab equipment
- **Data Provided**: Distance measurements (cm) converted to volume remaining
- **Pin Configuration**: Trigger (Pin 9), Echo (Pin 10)
- **Measurement Range**: 2-400 cm
- **Usage**: Tracks the pinch of the thumb to simulate hand pinching burette

#### 2. **MPU6050 (6-axis IMU)**

- **Purpose**: Detects burette knob rotation and tilt angle
- **Data Provided**:
  - Accelerometer data (X, Y, Z axes)
  - Gyroscope data (rotational velocity)
  - Calculated rotation angle in degrees
- **Communication**: I2C (Address: 0x68)
- **Usage**: Precise rotation detection for volume dispensing control

### Arduino Connection

**Serial Communication**: USB connection at 9600 baud

**Data Format** (JSON over Serial):

```json
{
  "rotation": 45.5,
  "distance": 12.3,
  "volume": 4.7
}
```

### How It Works

1. Arduino continuously reads sensor data
2. Data is serialized and sent to the web app via WebSerial API
3. React component processes sensor readings
4. Volume calculations updated based on ultrasonic measurements and mpu measurements
5. Rotation angle triggers animation and pH recalculations

### Fallback Mode

If Arduino is not connected, the application:

- Allows manual knob rotation control via mouse/touch
- Uses calculated volume based on knob angle only
- Maintains all chemistry simulation functionality

## 🧪 How to Use

1. **Set Initial Conditions**: Use the Settings icon to configure HCl and NaOH concentrations
2. **Control the Burette**: Rotate the knob to dispense solution
3. **Monitor pH Changes**: Watch the pH value update in real-time
4. **Complete Titration**: Continue until you reach the equivalence point
5. **Review Statistics**: Check final accuracy and statistics after completion

## 🔬 Chemistry Simulation

The app simulates acid-base titration with:

- Henderson-Hasselbalch pH calculations
- Real-time volume tracking
- Equivalence point detection
- Visual representation of liquid dispersion

## 🐛 Debugging

- Open DevTools (F12) to view console logs
- Check network tab for serial connection status
- Verify concentrations are set correctly in Settings

## 📝 License

This project is for educational purposes.

## 👥 Contributors

- Development Team

## 📞 Support

For issues or feature requests, please refer to the developer notes.
