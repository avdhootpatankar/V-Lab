# Project Requirements - V-Lab Virtual Titration Laboratory

## 📋 System Requirements

### Runtime Environment

- **Node.js**: 16.0.0 or higher
- **npm**: 8.0.0 or higher (or yarn 3.x or pnpm 7.x)
- **OS**: Windows, macOS, or Linux
- **Browser**: Modern browser with ES2020+ support
  - Chrome 90+
  - Firefox 88+
  - Safari 14+
  - Edge 90+

### Hardware Requirements

- **Minimum CPU**: Dual-core processor
- **Minimum RAM**: 2GB
- **Display**: 1024x768 resolution minimum (1366x768 recommended)
- **GPU**: Optional, but hardware acceleration recommended

### Arduino Hardware (Optional)

- **Microcontroller**: Arduino Uno, Nano, or compatible board
- **Sensors**:
  - HC-SR04 Ultrasonic Sensor
  - MPU6050 6-axis IMU (Accelerometer + Gyroscope)
- **Connection**: USB Type A-to-B cable
- **Power**: 5V regulated supply from Arduino

## 📦 Project Dependencies

### Production Dependencies

```json
{
  "react": "^18.3.1", // UI library
  "react-dom": "^18.3.1", // React DOM rendering
  "lucide-react": "^0.344.0" // Icon library
}
```

### Development Dependencies

```json
{
  "typescript": "^5.5.3", // Type checking
  "vite": "^5.4.2", // Build tool & dev server
  "@vitejs/plugin-react": "^4.3.1", // React support in Vite
  "tailwindcss": "^3.4.1", // CSS utility framework
  "autoprefixer": "^10.4.18", // CSS vendor prefixes
  "postcss": "^8.4.35", // CSS processing
  "eslint": "^9.9.1", // Code linting
  "@eslint/js": "^9.9.1", // ESLint rules
  "typescript-eslint": "^8.3.0", // TypeScript linting
  "eslint-plugin-react-hooks": "^5.1.0-rc.0", // React Hooks rules
  "eslint-plugin-react-refresh": "^0.4.11", // React refresh rules
  "@types/react": "^18.3.5", // React type definitions
  "@types/react-dom": "^18.3.0", // React DOM type definitions
  "globals": "^15.9.0" // Global variable definitions
}
```

## 🎯 Functional Requirements

### Core Features

1. **Virtual Burette Interface**

   - Interactive knob rotation control
   - Real-time volume tracking
   - Visual liquid level indicator
   - Smooth animation of solution dispensing

2. **Chemical Calculation Engine**

   - Accurate pH calculation based on HCl-NaOH titration
   - Support for variable concentrations
   - Equivalence point detection
   - Real-time updates during titration

3. **User Interaction**

   - Adjustable chemical concentrations
   - Reset/restart functionality
   - Statistics display panel
   - Settings/configuration modal

4. **Serial Communication & Arduino Integration (Optional)**

   - WebSerial API support for Arduino hardware connection
   - Real-time MPU6050 rotation data (burette knob control)
   - Real-time HC-SR04 ultrasonic distance measurement (liquid level)
   - Fallback to manual controls if Arduino unavailable
   - Graceful error handling for disconnection
   - JSON data format over 9600 baud serial connection

5. **Visual Feedback**
   - Color-coded pH display (acidic to basic)
   - Animated liquid flow (drops vs. stream)
   - Progress indicators
   - Connection status display

## 🏗️ Technical Architecture Requirements

### Frontend Stack

- **Framework**: React 18+ (Functional components with Hooks)
- **Language**: TypeScript with strict mode
- **Build Tool**: Vite 5+
- **Styling**: Tailwind CSS 3+
- **State Management**: React Hooks (useState, useEffect, useRef)
- **Icons**: Lucide React SVG icons

### Code Quality

- **Linting**: ESLint with TypeScript support
- **Type Safety**: 100% TypeScript coverage
- **Module System**: ES6 modules
- **Code Style**: Enforced via ESLint configuration
  API\*\*: For Arduino serial communication (optional)
  - Requires HTTPS or localhost
  - Supported browsers: Chrome 89+, Edge 89+
- **LocalStorage**: For potential future data persistence
- **Canvas/SVG**: For UI rendering

## 🤖 Arduino Requirements (Optional Hardware Integration)

### Microcontroller Specifications

- **Board**: Arduino Uno, Nano, or fully compatible clones
- **Operating Voltage**: 5V
- **Flash Memory**: Minimum 32KB
- **SRAM**: Minimum 2KB
- **Serial Communication**: UART at 9600 baud

### HC-SR04 Ultrasonic Sensor

- **Purpose**: Real-time burette liquid level detection
- **Working Voltage**: 5V DC
- **Working Current**: 15mA max
- **Frequency**: 40kHz
- **Measurement Range**: 2cm - 400cm
- **Measurement Accuracy**: ±3mm
- **Output Format**: Pulse duration (high level duration = distance × 58μs)
- **Usage**: Sends distance data to calculate remaining solution volume

### MPU6050 6-Axis IMU

- **Purpose**: Detect burette knob rotation and orientation
- **Communication**: I2C protocol at 400kHz
- **Default I2C Address**: 0x68 (0x69 with AD0 pulled high)
- **Operating Voltage**: 3.3V - 5V
- **Operating Current**: 3.5mA
- **Sensors Included**:
  - 3-axis Accelerometer (±16g range typical)
  - 3-axis Gyroscope (±2000°/s range typical)
- **Output Data Rate**: Configurable up to 8kHz
- **Usage**: Rotational angle detection on Z-axis for knob control

### Arduino Firmware Requirements

- **Language**: C/C++ (Arduino IDE or PlatformIO)
- **Required Libraries**:
  - `Wire.h` (I2C communication for MPU6050)
  - `MPU6050.h` (MPU6050 driver library)
  - Serial communication for sensor data transmission
- **Baud Rate**: 9600 (fixed for web serial communication)
- **Data Format**: JSON serialized strings with newline terminator
- **Sensor Polling Rates**:
  - MPU6050: 100Hz (10ms interval)
  - HC-SR04: 20Hz (50ms interval) - prevents blocking

### Data Communication Protocol

**Serial Output Format (JSON):**

```json
{
  "rotation": 45.75,
  "distance": 12.3,
  "volume": 5.2
}
```

**Line Format**: Single JSON object per line, terminated with `\n`

**Expected Frequency**: ~20Hz (50ms per reading)

### Calibration Requirements

- **MPU6050**: Initialize with sample rate divider and digital low-pass filter
- **HC-SR04**:
  - Mounting distance from liquid surface: Must be calibrated
  - Max distance = 0mL (empty)
  - Min distance = burette capacity (full)
  - Conversion formula: `volume = (maxDistance - currentDistance) * calibrationFactor`

### Environmental Constraints

- **Temperature Range**: 0°C to 65°C (typical operation)
- **Humidity**: Non-condensing environment preferred
- **Vibration**: Minimize movement during measurements
- **Electromagnetic Interference**: Keep away from high-frequency RF sourcestion (optional)
- **WebSerial**: For hardware communication (optional)
- **LocalStorage**: For potential future data persistence
- **Canvas/SVG**: For UI rendering

## 🔐 Non-Functional Requirements

### Performance

- Page load time: < 3 seconds on standard connection
- Animation frame rate: 60 FPS minimum
- pH calculation response time: < 100ms
- UI responsiveness: < 200ms for user interactions

### Usability

- Intuitive controls (knob rotation)
- Clear visual feedback for all actions
- Accessible color contrasts (WCAG AA)
- Responsive design (works on tablets)

### Reliability

- No memory leaks during extended use
- Graceful error handling
- Fallback functionality if serial connection fails
- Data persistence within session

### Maintainability

- Clean, readable code
- Documented complex logic (pH calculations)
- Consistent naming conventions
- Modular component structure (future consideration)

## 🚀 Build & Deployment Requirements

### Build Output

- **Target Format**: Single Page Application (SPA)
- **Output Directory**: `dist/`
- **Asset Optimization**: Minified, optimized for production
- **Source Maps**: Generated for debugging (optional in production)

### Deployment

- Supports deployment to any static file hosting
- No server-side dependencies required
- Client-side only application
- CORS not required for basic functionality

## 🧪 Testing Requirements

### Current Status

- No automated tests configured
- Manual testing approach

### Recommended Future Testing

- Unit tests for pH calculation logic
- Integration tests for serial communication
- E2E tests for user workflows
- Visual regression tests

## 📝 Code Style & Standards

### TypeScript

- Strict mode enabled
- No implicit `any` types
- Proper interface definitions for data structures
- Type annotations for function parameters and returns

### React

- Functional components only
- Hooks for state and side effects
- Proper dependency arrays for useEffect
- Memoization where performance critical

### Naming Conventions

- Components: PascalCase (e.g., `BuretteDisplay`)
- Functions: camelCase (e.g., `calculatePH`)
- Constants: UPPER_SNAKE_CASE (e.g., `MAX_FLOW_RATE`)
- Files: kebab-case or PascalCase for components

### CSS/Styling

- Tailwind utility classes preferred
- Custom CSS in `index.css` for globals
- No inline styles (except for dynamic values)
- Responsive design mobile-first approach

## 🔄 Version Control Requirements

- **VCS**: Git
- **.gitignore**: Properly configured to exclude:

  - `node_modules/`
  - `dist/`
  - `build/`
  - `.env` files
  - Editor-specific files (`.vscode`, `.idea`)
  - OS files (`.DS_Store`, `Thumbs.db`)

- **package.json & package-lock.json**: MUST be committed

## 🌍 Browser Compatibility

### Required Support

- Chrome: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Edge: Latest 2 versions

### Optional Features (with graceful degradation)

- WebSerial API (fallback to manual input)
- WebGL (fallback to 2D rendering)

## 📱 Responsive Design Breakpoints

- **Mobile**: < 640px (not primary target)
- **Tablet**: 640px - 1024px (supported)
- **Desktop**: > 1024px (primary target)

## 🔐 Security Considerations

- No sensitive data handling
- No authentication required
- Input validation for user settings
- XSS protection through React's built-in escaping

## 📊 Accessibility Requirements

- WCAG 2.1 Level AA compliance
- Semantic HTML structure
- Proper contrast ratios (4.5:1 for text)
- Keyboard navigation support (future enhancement)
- Screen reader compatibility (future enhancement)

---

**Document Version**: 1.0  
**Last Updated**: January 2026  
**Status**: Active
