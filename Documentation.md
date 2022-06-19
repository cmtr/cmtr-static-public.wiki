# Documentation

## Deployment

### File Pre-processing

The M4 Macro Processing tool included in all UNIX based systems is used to pre-process files in the repository. It will process any file with the extension ".m4" and save the output to a file in the same directory with the file extension removed. I.e. "article.md.m4" will become "article.md". All files will be executed with a working directory reference to it's own directory. I.e. all file references within a M4 file should be relative to itself.