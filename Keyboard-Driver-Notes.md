Keyboard driver takes on a three-layer structure:

- matrix
- layout
- IME

Matrix and layout are handled inside the `keyboard` server. IME will be handled in a separate `IME` server.
