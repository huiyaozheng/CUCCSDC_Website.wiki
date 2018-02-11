Society name: CU Chinese Cultural Society Drama Club

Mailing list: cuccsdc-publicity

To connect to SRCF desktop, use bash command
```
ssh CRSid@shell.srcf.net  
```
To upload files, use bash command
```
scp local_file_path CRSid@files.srcf.net:/home/CRSid/cuccsdc/public_html
```
To upload a folder, add option `-r`. Uploaded new files will overwrite the old ones.


Alternatively, use Git. cd into the public_html directory and
```
git clone https://github.com/huiyaozheng/CUCCSDC_Website.git .
```
```