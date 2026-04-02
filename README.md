# RSA Cryptography Project – Option 1

## Project Overview
This project is a browser-based HTML application that demonstrates the RSA cryptographic protocol. It implements both **encryption/decryption** and **authentication through digital signatures**, following the architecture required for **Option I: Cryptography**.

The program simulates communication between two users:
- **Sender A**
- **Receiver B**

The application shows the full RSA workflow:
1. Generate RSA keys for A
2. Generate RSA keys for B
3. Convert a plaintext message into numeric ASCII values
4. Sign the message with **A's private key**
5. Encrypt the signed message with **B's public key**
6. Decrypt the ciphertext with **B's private key**
7. Verify and recover the original message using **A's public key**

This demonstrates both:
- **Confidentiality**: only B can decrypt the message
- **Authentication**: B can verify that the message came from A

---

## Mathematical Background
RSA is based on number theory.

For each user, the program uses:
- two prime numbers: `p` and `q`
- modulus: `n = p × q`
- Euler's totient: `φ(n) = (p − 1)(q − 1)`
- public exponent: `e`
- private exponent: `d`, where

`e × d ≡ 1 mod φ(n)`

The RSA formulas used are:

### Encryption / Public-key Operation
`E(m) = m^e mod n`

### Decryption / Private-key Operation
`D(c) = c^d mod n`

### Digital Signature by A
For each message block `m`:

`signature = m^dA mod nA`

### Encryption for B
`cipher = signature^eB mod nB`

### Decryption by B
`signedRecovered = cipher^dB mod nB`

### Verification with A's Public Key
`recovered = signedRecovered^eA mod nA`

If the process is correct, `recovered` equals the original message block.

---

## How the Program Works
The application is implemented as a single HTML file with embedded JavaScript and CSS. HTML is used for the structure and user interface, JavaScript is used for the RSA calculations and logic, and CSS is used for the styling and layout of the page.

### 1. Key Generation for A and B
The user enters values for:
- `pA`, `qA`, `eA`
- `pB`, `qB`, `eB`

The program then:
- checks if `p` and `q` are prime
- computes `n`
- computes `φ(n)`
- checks that `gcd(e, φ(n)) = 1`
- computes `d` using the modular inverse

### 2. Message Encoding
The plaintext message is converted character-by-character into ASCII values. This keeps the implementation simple and easy to understand.

### 3. Signing
Each ASCII value is signed using A's private key.

### 4. Encryption
The signed values are encrypted using B's public key.

### 5. Decryption
B decrypts the ciphertext using B's private key.

### 6. Verification
The decrypted signed values are verified using A's public key.

### 7. Recovery of Plaintext
The recovered ASCII values are converted back into text.

---

## How to Run the Project
1. Open `index.html` in a web browser.
2. Enter prime values for A and B, or use the default values.
3. Click **Generate A Keys**.
4. Click **Generate B Keys**.
5. Type a plaintext message.
6. Click **Run Full RSA Process**.
7. Observe each step of the RSA workflow.

---

## Example Test Values
Use the following values:

### A
- `pA = 17`
- `qA = 11`
- `eA = 7`

### B
- `pB = 19`
- `qB = 13`
- `eB = 5`

These values work correctly for demonstrating the RSA process.

---

## Conclusion
This project successfully implements the RSA protocol in HTML and JavaScript. It demonstrates:
- key generation
- encryption
- decryption
- digital signatures
- authentication

The final application follows the required architecture for secure communication from A to B and provides a clear visual explanation of each mathematical step.