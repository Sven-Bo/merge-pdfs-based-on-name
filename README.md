# Merge PDFs based on name using Python

In this tutorial, you will learn how to combine pdfs by name using Python. In particular, we will be using the PyPDF2 module. This is a fast and easy way to merge pdf files without copying and pasting.

> **Updated November 2026:** The video uses `PdfFileMerger` and `PdfFileReader` from PyPDF2. Both were removed in PyPDF2 3.0, and PyPDF2 itself is no longer maintained: its successor is [pypdf](https://pypdf.readthedocs.io/en/stable/). `merge_pdfs.py` now uses `PdfWriter` from pypdf (`merger = PdfWriter()`, then `merger.append(...)` for each file). Install it with `pip install pypdf` (or `pip install -r requirements.txt`). The rest of the script works as shown in the video.

## Video Tutorial
[![YouTube Video](https://img.youtube.com/vi/tEhBD8JcG7Q/0.jpg)](https://youtu.be/tEhBD8JcG7Q)

# Sample Output
![Sample Output](demo.jpg?raw=true "Sample Output")

## Requirements
```
pypdf>=6.0.0
```

## Learn Excel Automation with Python
If this repo helped you, my [Excel Automation Course](https://pythonandvba.com/excel-automation-course/) teaches the full workflow from zero: Python for Excel users, xlwings, pandas and real projects.

Also check out my other [tools and templates](https://pythonandvba.com/solutions).

## Connect with Me
- **YouTube:** [CodingIsFun](https://youtube.com/c/CodingIsFun)
- **Website:** [PythonAndVBA](https://pythonandvba.com)
- **LinkedIn:** [Sven Bosau](https://www.linkedin.com/in/sven-bosau/)
- **Contact:** [Get in Touch](https://pythonandvba.com/contact)
## Support
If you find this project helpful, consider buying me a coffee. 

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://pythonandvba.com/coffee-donation)
