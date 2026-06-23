# Installation and Setup

Follow the steps below to set up the ASH-Model repository:

### Prerequisites
- A TeX distribution (e.g., MikTeX, TexLive) for compiling `.tex` files.
- Python >= 3.8
- Recommended Python packages:
    - `numpy`
    - `sympy`
    - `matplotlib`

### Installation
1. Clone the repository:
    ```bash
    git clone https://github.com/flynn33/ASH-Model.git
    cd ASH-Model
    ```

2. Install Python dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3. Compile your TeX files:
    ```bash
    cd tex
    pdflatex ASH_Model_Proofs.tex
    ```

Your environment is now ready to run simulations or compile derivations.