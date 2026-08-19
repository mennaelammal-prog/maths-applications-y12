Year 12 ATAR Mathematics Applications (Units 3 & 4)
====================================================

CONTENTS
  PDFs
    Year12_Maths_Applications_Workbook.pdf   90 pp A4
    Year12_Maths_Applications_AnswerKey.pdf  39 pp A4

  LaTeX (workbook)
    preamble.tex  frontmatter.tex  main.tex  appendix.tex
    ch01.tex … ch09.tex (one file per chapter)

  LaTeX (answer key)
    answers.tex                 — self-contained master, produces AnswerKey.pdf
    key_preamble.tex            — box macros
    key_frontmatter.tex         — answer-key front matter
    key_ch01.tex … key_ch05.tex — early-format draft fragments (superseded by answers.tex)

Build answers.pdf:    pdflatex answers.tex   (run twice for TOC)
Build workbook.pdf:   pdflatex main.tex      (run twice for TOC)

Practice question count: 273
  Chapter 1  32   Bivariate Data Introduction
  Chapter 2  31   Bivariate Data Analysis
  Chapter 3  24   Growth and Decay in Sequences
  Chapter 4  32   Graphs and Networks
  Chapter 5  23   Paths and Cycles
  Chapter 6  30   Time Series Analysis
  Chapter 7  63   Loans, Investments and Annuities
  Chapter 8  23   Trees, Flow and Assignment
  Chapter 9  15   Critical Path Analysis
