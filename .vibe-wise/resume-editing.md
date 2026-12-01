# Editing the resume PDFs

public/Dhruv_Gupta.pdf (served) and data/Dhruv_Gupta_Resume.pdf are ReportLab output with no source script in the repo.
Each block is positioned on its own ("1 0 0 1 x y cm"), so edit with pikepdf: shift later blocks, append new text, move link annotations with their text, re-center lines whose width changed, then render with pymupdf to check.
