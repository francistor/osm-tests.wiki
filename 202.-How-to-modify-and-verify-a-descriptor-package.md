Uncompress the file

`tar xvf descriptor.tar.gz`

Modify the files as needed.

Validate the .yaml file with the descriptor using

`./devops/descriptor-packages/tools/validate_descriptor.py /path/to/yaml/file`

Change the contents of the checksums.txt file, calculating the hash of the files modified using the md5sum command.

`find . -type f -exec md5sum {} + > checksums.txt`

Compress again the file

`tar -czvf new_descriptor.tar.gz /path/to/directory`