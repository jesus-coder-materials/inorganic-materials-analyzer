**Inorganic Materials Availability Checker (IMACH)**

A Python GUI application for analyzing crystallographic and optoelectronic properties of inorganic compounds using the Materials Project API.

**Features**

- **Crystal Structure Analysis**
  - Detailed evaluation of lattice parameters, symmetry, and space groups.
- **Energy Band Gap Assessment**
  - Comparative analysis: **DFT (Density Functional Theory) vs. Experimental** data.
- **Crystal Chemistry & Bonding Rules**
  - Ionic radius assessment and coordination number determination.
  - Validation of **Pauling's Rules** (extended for ionic structures and compounds with mixed bonding character).
  - Application of the **Grimm-Sommerfeld Rule** (applicable to covalent and mixed-bonding compounds).
- **Multi-Component Compound Support**
  - Full compatibility with elemental, binary, ternary, quaternary, and other multinary compounds.

**Installation**

**Windows and Linux executables:** [Releases page](https://github.com/jesus-coder-materials/inorganic-materials-analyzer/releases). The executables are also in the repository root (IMACH.exe, IMACH.bin). 
The band-gap dataset is in data/band_gaps_experimental.txt.
1.	Download the latest release
2.	You must make the binary executable by running **chmod +x IMACH.bin** before executing it in Linux
3.	Extract and run the .exe or .bin file
4.	Enter your Materials Project API key on first launch

**Usage**

1.	Enter a chemical formula (e.g., GaAs, mp-149)
2.	Select the desired crystal structure
3.	Click "Analyze Phase"
4.	View results

**License**

GNU License - See LICENSE file

**Authors**

Jesús R. Marquina C.

Carlos Fernández
