# Kajabi Coupon Generator

A Python-based GUI application for automatically generating discount coupons on the Kajabi platform. This tool simplifies the process of creating promotional codes with customizable discount amounts, categories, and duration settings.

## Features

- **User-Friendly GUI**: Built with CustomTkinter for a modern, dark-themed interface
- **Flexible Discount Options**:
  - Custom discount percentage entry
  - 100% off free coupon option (automatically disables amount entry)
- **Category Selection**: Predefined categories for organized coupon management
- **Duration Control**: Option to set coupons with "forever" duration
- **Keyboard Support**: Press Enter to trigger the coupon generation

## Installation

1. Clone the repository:
```bash
git clone https://github.com/Maksym-TopDev/Kajabi_Coupon_Automation.git
cd Kajabi_Coupon_Automation
```

2. Install required dependencies:
```bash
pip install customtkinter
```

3. Ensure you have the `automations.py` module in the same directory (contains the automation logic)

## Usage

1. Run the application:
```bash
python main.py
```

2. Configure your coupon settings:
   - Enter discount amount (or check "100% Off Free Coupon")
   - Select a category from the dropdown
   - Choose duration options
   
3. Click "Go" or press Enter to generate the coupon

## Categories Available

- JETSON (default)
- OAK
- YOLONAS
- INFLUENCER
- AGRICULTURE
- TRADING
- SELF DRIVING CAR
- GAN
- UNET
- LANGCHAIN

## Requirements

- Python 3.6+
- customtkinter library
- Additional automation dependencies (specified in automations.py)

## Project Structure

```
kajabi-coupon-generator/
├── main.py          # Main application GUI
├── automations.py   # Automation logic for coupon generation
├── README.md        # This file
└── requirements.txt # Project dependencies
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
