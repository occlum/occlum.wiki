### Q: Does an Occlum instance directory correspond to only one binary, or does an Occlum instance directory contain multiple binaries? If yes, do they all belong to the security zone?
+ A: Occlum is a multiprocess LibOS, which means that a user could add multiple executables into one Occlum instance and all those applications are able to work together. Technically, all those applications are running in the same Enclave, so there are in the same security zone.

### Q: If there are two executables in an Occlum instance, is it possible to execute both of them by using occlum_pal_exec()?
+ A: The short answer is yes. But the user could only run one of them by occlum_pal_exec() at a time. If you want to run both of them at the same time, one of the application could spawn the other, or you could prepare a script to launch them in the script one by one.

### Q: Is there a way to share memory between an Enclave with Occlum instance?
+ A: No, Occlum does not support shared memory with other Occlum instances or enclaves.

### Q: How many CPU cores can be used inside Occlum/Enclave?
+ A: The host OS manages the CPU resource, and doing the scheduling. So it is totally controlled by host OS that how many cpus are running the applications inside Occlum.  