# Developer Notes - V-Lab Virtual Titration Laboratory

## 📌 Project Overview

V-Lab is a React-based educational simulation of acid-base titration using a virtual burette interface. The application performs real-time pH calculations based on chemical reactions between HCl and NaOH.

## 🏗️ Architecture

### Main Component: `App.tsx`

The entire application is contained in a single React component with the following responsibilities:

1. **State Management**

   - Serial connection status
   - Chemical concentrations (HCl, NaOH)
   - Volume added and pH tracking
   - Burette knob rotation state
   - Titration statistics

2. **Key State Variables**

   - `isConnected`: Serial port connection status
   - `volumeAdded`: Total mL of solution dispensed
   - `pH`: Current pH value
   - `knobAngle`: Cumulative burette knob rotation
   - `flowRate`: mL/second flow rate
   - `dropAnimation`: Visual flow state ('drops', 'stream', or 'none')

3. **Core Functions**
   - `calculatePH()`: Computes pH using Henderson-Hasselbalch equation
   - `calculateFlowRate()`: Determines dispensing speed from knob rotation
   - `handleSerialData()`: Processes incoming serial sensor data
   - `resetExperiment()`: Resets all values for new titration

## 🔧 Key Features & Implementation

### 1. Burette Knob Mechanics

- Tracks cumulative rotation in degrees
- Maps rotation to volume dispensed (1° ≈ specific mL)
- Differentiates between single/multiple rotations
- Smooth continuous dispensing based on rotation speed

### 2. pH Calculation

Uses the Henderson-Hasselbalch equation:

```
pH = pKa + log([A-]/[HA])
```

Iteratively adjusts pH based on:

- Volume of NaOH added
- Concentration of HCl
- Buffer capacity of the solution

### 3. Flow Rate & Animation

- **Drops**: Slow flow (< 0.5 mL/s) - individual droplets
- **Stream**: Fast flow (> 0.5 mL/s) - continuous stream
- **Max Flow**: Prevents unrealistic dispensing rates

### 4. Serial Communication & Arduino Integration

- Attempts WebSerial connection for Arduino hardware
- Receives sensor data: MPU6050 rotation and HC-SR04 ultrasonic distance
- Processes and validates incoming sensor data
- Falls back to manual UI controls if Arduino unavailable

#### Arduino Sensor Data Processing

**MPU6050 Rotation (Z-axis):**

- Tracks burette knob rotation in degrees
- Used to calculate volume dispensed
- Differentiates between manual and sensor-based control

**HC-SR04 Ultrasonic Distance:**

- Measures distance from sensor to liquid surface
- Converts distance to actual volume in mL
- Provides real-time level feedback
- Calibration: Maximum distance = 0 mL, Minimum distance = max volume

**Data Reception Format:**

```javascript
// Expected serial data structure
{
  rotation: number,      // Degrees (0-360+)
  distance: number,      // cm (2-400)
  volume: number         // mL (calculated)
}
```

## 🎨 UI Components

### Main Display

- **Burette Visualization**: SVG graphic with animated level indicator
- **pH Display**: Large numerical readout with color coding (red/orange/green/blue)
- **Volume Counter**: Tracks total mL dispensed
- **Statistics Panel**: Shows final experiment data

### Controls

- **Knob Rotation**: SVG-based rotatable control element
- **Settings Panel**: Modal for adjusting concentrations
- **Reset Button**: Clears all data and starts fresh
- **Connection Indicator**: Shows serial port status

## 📊 Data Flow

```
User Input (Knob/Settings)
    ↓
State Update (knobAngle, concentration)
    ↓
Calculations (pH, flowRate)
    ↓
UI Re-render
    ↓
Animation Updates (visual feedback)
```

## 🐛 Debugging Tips

1. **Check Console**: React component renders and state changes log useful info
2. **Inspect State**: Use React DevTools to monitor state updates
3. **Test pH Logic**: Verify calculations match expected values at known points
4. **Serial Issues**: Check browser console for WebSerial API errors
5. **Performance**: Use Chrome DevTools Performance tab if animations lag

## 🔄 Development Workflow

### Setup

```bash
npm install
npm run dev
```

### Code Style

- Follow ESLint rules (run `npm run lint`)
- Use TypeScript strict mode
- Component names in PascalCase
- Function names in camelCase

### Making Changes

1. Edit files in `src/` directory
2. Vite hot-reloads automatically
3. Check console for TypeScript errors
4. Run `npm run lint` before committing

## 📦 Dependencies

- **react**: UI library
- **react-dom**: DOM rendering
- **typescript**: Type safety
- **tailwindcss**: Utility-first styling
- **lucide-react**: SVG icon library
- **vite**: Build tool and dev server

## 🚀 Build & Deployment

### Development

```bash
npm run dev
```

### Production

```bash
npm run build      # Creates optimized dist/ folder
npm run preview    # Test production build locally
```

## ⚡ Performance Considerations

- Component re-renders on every state change (consider React.memo for sub-components if needed)
- Animation frames update continuously - optimize if experiencing lag
- SVG rendering is efficient for this scale
- Consider virtualizing list renders if statistics grow large

## 🤖 Arduino Hardware Setup

### Required Components

- Arduino Uno/Nano (recommended)
- HC-SR04 Ultrasonic Sensor (burette level detection)
- MPU6050 6-axis IMU (rotation detection)
- USB A-to-B cable for Arduino connection
- Jumper wires and breadboard

### Pin Configuration

| Component       | Arduino Pin | Function                 |
| --------------- | ----------- | ------------------------ |
| HC-SR04 Trigger | 9           | Ultrasonic pulse trigger |
| HC-SR04 Echo    | 10          | Ultrasonic echo receive  |
| MPU6050 SDA     | A4          | I2C Data line            |
| MPU6050 SCL     | A5          | I2C Clock line           |
| MPU6050 VCC     | 5V          | Power                    |
| MPU6050 GND     | GND         | Ground                   |
| HC-SR04 VCC     | 5V          | Power                    |
| HC-SR04 GND     | GND         | Ground                   |

### Arduino Code Structure

Expected Arduino sketch should:

1. Initialize both sensors at startup
2. Read MPU6050 at 100Hz (gyroscope + accelerometer)
3. Read HC-SR04 at 20Hz (prevents sensor blocking)
4. Serialize data as JSON and send via Serial at 9600 baud
5. Handle sensor errors gracefully

### Connection Troubleshooting

- **No connection**: Check USB cable, driver installation, correct COM port
- **Garbled data**: Verify baud rate is 9600, check wire connections
- **Missing sensors**: Verify I2C addresses, pull-up resistors on SDA/SCL
- **Inconsistent readings**: Calibrate MPU6050, check ultrasonic mounting

## 🔮 Future Enhancements

- [ ] Multi-step titrations (weak acid, weak base)
- [ ] Data export (CSV/JSON)
- [ ] Experiment replay/comparison
- [ ] Refactoring into smaller components
- [ ] Custom indicator colors
- [ ] Temperature effects on pH (DHT22 sensor)
- [ ] Persistent data storage (localStorage)
- [ ] Pressure sensor integration
- [ ] Wireless connection via Bluetooth module
- [ ] Calibration wizard for sensors

## 🤝 Code Quality

### Current State

- Single component (monolithic)
- Inline styles mixed with Tailwind
- Multiple responsibilities in one file

### Suggested Refactoring

1. Extract burette visualization to separate component
2. Create custom hooks for pH calculations
3. Separate serial communication logic
4. Create reusable UI components (buttons, panels, displays)

## 🔐 Known Limitations

- No real-time database (data lost on refresh)
- Serial communication limited to supported browsers
- No dark mode support currently
- Mobile gestures not implemented for knob control

## 📖 References

- [Vite Documentation](https://vitejs.dev)
- [React Documentation](https://react.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [Henderson-Hasselbalch Equation](https://en.wikipedia.org/wiki/Henderson%E2%80%93Hasselbalch_equation)
- [WebSerial API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)

---

**Last Updated**: January 2026
**Version**: 0.0.0
