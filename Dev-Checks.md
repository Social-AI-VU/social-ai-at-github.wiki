Here are a list of things that devs should check before merging changes into the repository:

1. No f-strings
* Python 2 is incompatible with f-strings, which is used by the Naoqi robots. To ensure compatibility, all f-strings should be replaced using the format() method instead.
2. No Unix utilities
* Windows machines do not support Unix utilities like grep, awk, etc. so these should be avoided in any code.