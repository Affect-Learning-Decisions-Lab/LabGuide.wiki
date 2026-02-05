# characters count in pdf complied with latex

This is a mystery temporary obscure solution that work sometime and sometimes not at all

```
gs -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -dPDFSETTINGS=/prepress -sOutputFile=flattened.pdf original.pdf

```

The other trick might be to enter the figures in png