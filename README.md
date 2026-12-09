# 🔐 Secure File Encryption & Decryption

**A Python-Based File Security Application Using AES Encryption**

A simple desktop application designed to protect files through encryption and decryption using the Advanced Encryption Standard (AES). It provides a graphical interface that allows users to securely encrypt files and recover them using the correct secret key.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![AES](https://img.shields.io/badge/Encryption-AES-green)
![PyCryptodome](https://img.shields.io/badge/Library-PyCryptodome-orange)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-red)
![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blueviolet)

---

## 📌 Overview

Secure File Encryption & Decryption is a Python-based cybersecurity project that focuses on file confidentiality using symmetric-key cryptography.

The application uses AES encryption in CBC (Cipher Block Chaining) mode with randomly generated Initialization Vectors (IVs).

It provides a Tkinter-based graphical user interface through which users can select files, enter encryption keys, encrypt files, and decrypt previously encrypted files.

## 🚀 Key Features

- **AES Encryption:** Protects file contents using the Advanced Encryption Standard.
- **File Decryption:** Recovers original file contents using the correct secret key.
- **Multiple AES Key Sizes:** Supports AES-128, AES-192, and AES-256.
- **CBC Mode:** Uses Cipher Block Chaining for encryption.
- **Random IV Generation:** Generates a random 16-byte Initialization Vector.
- **File Selection:** Allows users to browse and select files.
- **Secret Key Input:** Uses a user-provided encryption key.
- **Automatic Output:** Generates encrypted and decrypted output files.
- **Graphical Interface:** Provides a simple desktop application using Tkinter.
- **Error Handling:** Displays operation results and errors through the GUI.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Tkinter | Graphical user interface |
| PyCryptodome | Cryptographic operations |
| AES | Symmetric encryption algorithm |
| CBC | Encryption mode |
| Crypto.Random | Random IV generation |
| OS | File handling operations |

## 🔐 Encryption Specifications

| Component | Details |
|---|---|
| Algorithm | AES |
| Mode | CBC (Cipher Block Chaining) |
| Block Size | 128 bits |
| IV Size | 16 bytes |
| AES-128 Key | 16 bytes |
| AES-192 Key | 24 bytes |
| AES-256 Key | 32 bytes |
| Padding | PKCS7-style padding |

## 📂 Project Structure

```text
Secure-File-Encryption-Decryption/
│
├── Secure_File_Encryption_and_Decryption/
│   └── Application source files
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/hackeradityagupta/Secure-File-Encryption-Decryption.git
```

### 2. Navigate to the Project Directory

```bash
cd Secure-File-Encryption-Decryption
```

### 3. Navigate to the Application Folder

```bash
cd Secure_File_Encryption_and_Decryption
```

### 4. Install Dependencies

```bash
pip install pycryptodome
```

**Note:** Tkinter is included with many standard Python installations. Linux users may need to install `python3-tk` separately.

### 5. Run the Application

Run the main Python application file:

```bash
python filename.py
```

Replace `filename.py` with the actual Python entry-point filename in the project directory.

## 🖥️ How to Use

1. Launch the application.
2. Click the Browse button to select a file.
3. Enter a valid AES encryption key.
4. Select the Encrypt option.
5. The application encrypts the selected file.
6. The encrypted file is saved with the `.enc` extension.
7. To recover the original file, select the encrypted file.
8. Enter the same secret key used during encryption.
9. Select the Decrypt option.
10. The decrypted file is saved with the `.dec` extension.

## 🧠 How It Works

### File Encryption Workflow

```text
       Original File
             |
             v
       Select File
             |
             v
       Read File Data
             |
             v
       Apply Padding
             |
             v
       Generate Random IV
             |
             v
       AES-CBC Encryption
             |
             v
       Combine IV + Ciphertext
             |
             v
       Save Encrypted File
             |
             v
          File.enc
```

### File Decryption Workflow

```text
       Encrypted File
             |
             v
       Read Encrypted Data
             |
             v
       Extract IV
             |
             v
       AES-CBC Decryption
             |
             v
       Remove Padding
             |
             v
       Recover Original Data
             |
             v
       Save Decrypted File
             |
             v
          File.dec
```

## 📚 Cryptographic Concepts Used

**1. AES (Advanced Encryption Standard)**

AES is a symmetric-key encryption algorithm that uses the same secret key for encryption and decryption.

**2. CBC (Cipher Block Chaining)**

CBC is an encryption mode in which each plaintext block is combined with the previous ciphertext block before encryption.

**3. Initialization Vector (IV)**

An IV is a randomly generated 16-byte value used to initialize the CBC encryption process.

**4. Padding**

Padding ensures that file data is a multiple of the AES block size before encryption.

**5. Symmetric Cryptography**

Symmetric encryption uses the same secret key to encrypt and decrypt information.

## 🔒 Security Considerations & Limitations

- The current implementation uses AES-CBC without built-in authentication.
- CBC encryption alone does not guarantee file integrity.
- The secret key must be kept confidential.
- Incorrect keys or modified encrypted files may cause decryption errors or corrupted output.
- The current implementation is intended for educational purposes rather than production-grade file protection.

## 🔮 Future Improvements

- Implement AES-GCM authenticated encryption.
- Add password-based key derivation using PBKDF2 or Argon2.
- Implement file integrity verification.
- Add secure key generation and management.
- Improve the graphical user interface.
- Support large file encryption.
- Add encryption and decryption history.
- Implement secure key storage.
- Add drag-and-drop file selection.

## 🎯 Learning Outcomes

Through this project, I explored:

- Practical implementation of AES encryption.
- Symmetric cryptography concepts.
- CBC encryption mode.
- Initialization Vector generation.
- Cryptographic padding techniques.
- Secure file handling using Python.
- Encryption and decryption workflows.
- Building desktop applications using Tkinter.
- Understanding file confidentiality and cryptographic security.

## ⚠️ Disclaimer

This project is developed for educational and authorized cybersecurity research purposes only.

It is an experimental implementation and should not be used as the sole protection mechanism for sensitive or critical files.

## 👨‍💻 Author

**Aditya Gupta**

Cybersecurity Enthusiast | Network Security | Ethical Hacking | Cryptography

- GitHub: [@hackeradityagupta](https://github.com/hackeradityagupta)

---


  Learning Cybersecurity Through Practical Implementation.</strong>
  
  ⭐ If you find this project useful, consider giving it a star!
