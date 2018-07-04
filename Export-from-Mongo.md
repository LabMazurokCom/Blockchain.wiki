1. SSH to VM.

2. On VM: mongoexport --db DB_NAME --collection COLLECTION_NAME --out FILE_NAME --authenticationDatabase AUTH_DB_NAME -u USER_NAME -p PASSWORD

3. On local machine: scp USER_NAME@VM_PUBLIC_IP:FILE_ON_VM_TO_COPY FILE_ON_LM_TO_COPY_TO