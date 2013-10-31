## Convert CR/LF into LF

Convert CR/LF in the input file `input_file_with_crlf.txt` and writes the result into the file `output_file_with_lf.txt`.

```Shell
dos2unix -k -n input_file_with_crlf.txt  output_file_with_lf.txt
```

## What the character set encoding of a file?

```Shell
file -i  my_file
```

