# SDR Compensation Calculator

A clean, user-friendly frontend application for calculating SDR (Sales Development Representative) compensation with meetings, quota attainment, and accelerator tiers.

## 🚀 **New React + Tailwind CSS Version**

This project has been completely refactored with modern React and Tailwind CSS for a cleaner, more maintainable codebase.

### **Key Features:**
- **React 18** with modern hooks and functional components
- **Tailwind CSS** for consistent, responsive styling
- **Modular architecture** with separate components and utilities
- **Fixed accelerator multiplier logic** - now properly handles decimal multipliers
- **Clean vertical layout** with performance overview, tier breakdown, and profit & loss

### **Layout Structure:**
1. **Performance Overview Header** - Quota attainment % and total meetings
2. **3 Tier Cards Side by Side** - 100%, 101-150%, 150%+ with clear calculations
3. **Profit & Loss Section** - Commission → Gross → Tax → Net flow

### **Fixed Accelerator Logic:**
- **Before**: Multipliers like 185, 225 were treated as absolute euro values
- **After**: Automatically converts to decimal multipliers (185 → 1.85x, 225 → 2.25x)
- **Smart detection**: If value ≥ 100, divides by 100; if < 100, uses as-is

## 📦 **Setup Instructions**

### **Prerequisites:**
- Node.js (version 16 or higher)
- npm or yarn

### **Installation:**
```bash
npm install
```

### **Development:**
```bash
npm run dev
```

### **Build:**
```bash
npm run build
```

## 🏗️ **Project Structure**

```
src/
├── components/
│   ├── InputForm.jsx          # Input form with validation
│   ├── PerformanceHeader.jsx  # Performance overview header
│   ├── TierCard.jsx          # Individual tier display cards
│   └── ProfitLossSection.jsx # Profit & loss summary
├── utils/
│   └── calculations.js        # All calculation logic
├── App.jsx                    # Main application component
└── main.jsx                   # React entry point
```

## 🎯 **How It Works**

### **Tier Distribution Example (16 meetings, 10 quota):**
- **100% Tier**: 10 meetings × base rate
- **101-150% Tier**: 5 meetings × accelerated rate (1.85x)
- **150%+ Tier**: 1 meeting × premium rate (2.25x)

### **Calculation Flow:**
1. **Input validation** and data processing
2. **Tier breakdown** calculation with proper meeting distribution
3. **Commission calculation** for each tier
4. **Profit & loss** summary with tax deductions
5. **Annual projections** based on monthly performance

## 🎨 **Design Features**

- **Responsive grid layout** that works on all devices
- **Clean card-based design** with rounded corners and shadows
- **Consistent typography** using Inter font family
- **Color-coded sections** for easy visual scanning
- **Interactive elements** with hover effects and transitions

## 🔧 **Technical Improvements**

- **Separation of concerns** - UI components separate from business logic
- **Reusable components** for consistent styling and behavior
- **Utility functions** for clean, testable calculations
- **Modern React patterns** with hooks and functional components
- **Tailwind CSS** for maintainable, responsive styling

## 📱 **Browser Compatibility**

Works in all modern browsers:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🚀 **Future Enhancements**

- **Data persistence** with localStorage
- **Export functionality** for reports
- **Advanced scenarios** with multiple quota periods
- **Performance analytics** and trends
- **Mobile app** with React Native

## 📄 **License**

This project is open source and available under the MIT License.
