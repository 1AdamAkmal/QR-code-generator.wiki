
# QR Code Generator App

A user-friendly desktop application to generate, preview, and save QR codes. Built with Python, `ttkbootstrap` for a modern UI, and `qrcode` for generating QR codes.

![App Screenshot](./screenshot.png)

---

## Features

- **Generate QR Codes**: Encode text or URLs into scannable QR codes.
- **Preview QR Codes**: View the QR code within the app before saving.
- **Save QR Codes**: Save generated QR codes as `.png` files.

---

## Installation

### Prerequisites
- Python 3.8 or higher
- `pip` (Python package manager)

### Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/1AdamAkmal/qr-code-generator.git
   cd qr-code-generator
   ```

2. **Install Dependencies**:
   Install the required Python libraries using `pip`:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Application**:
   Execute the main application file:
   ```bash
   python app_main.py
   ```

---

## Usage

1. Launch the application.
2. Enter text or a URL in the input field.
3. Click **Preview QR Code** to see the QR code generated.
4. If satisfied, click **Save QR Code** to save the QR code as a `.png` file.

---

## Code Structure

The app follows an Object-Oriented Programming (OOP) design pattern, with modular components to ensure readability and maintainability.

### File Overview

```plaintext
project/
│
├── qr_generator.py        # Class for QR code generation logic.
├── ui_logic.py            # Class for handling UI logic and interaction.
├── app_main.py            # Entry point to initialize and run the application.
|__ requirements.txt       # Lists dependencies for the project.
```

---

## Dependencies

The app requires the following Python libraries:

- [[ttkbootstrap](https://github.com/israel-dryer/ttkbootstrap)](https://github.com/israel-dryer/ttkbootstrap): For modern UI styling.
- [[qrcode](https://github.com/lincolnloop/python-qrcode)](https://github.com/lincolnloop/python-qrcode): For generating QR codes.
- [[Pillow](https://python-pillow.org/)](https://python-pillow.org/): For image manipulation.

To install dependencies manually:
```bash
pip install ttkbootstrap qrcode pillow
```

Alternatively, use the provided `requirements.txt` file:
```bash
pip install -r requirements.txt
```

---

## Future Enhancements

- Allow customization of QR code colors.
- Support for different QR code error correction levels.
- Add the ability to generate batch QR codes from a file.

---

## Contributing

We welcome contributions! Here's how you can get involved:

1. Fork the repository:
   ```bash
   git fork https://github.com/1AdamAkmal/qr-code-generator.git
   ```

2. Create a feature branch:
   ```bash
   git checkout -b feature-branch
   ```

3. Commit your changes:
   ```bash
   git commit -m 'Add new feature'
   ```

4. Push to the branch:
   ```bash
   git push origin feature-branch
   ```

5. Create a pull request.

---

## License

This project is licensed under the MIT License. See the [[LICENSE](https://chatgpt.com/c/LICENSE)](LICENSE) file for details.

---

## Contact

Feel free to reach out for questions or feedback:

- **GitHub**: [[@1AdamAkmal](https://github.com/1AdamAkmal)](https://github.com/1AdamAkmal)
- **Email**: [adamakmal1342011@gmail.com](mailto:adamakmal1342011@gmail.com)
```
