Here we describe how to run a set of ipython engines and an ipython controller on a remote machine, and connect to the with a `Client` from your local machine.

1. On the remote machine start the cluster using `dacluster start` or `ipcluster --n=4 --engines=MPI`.

2. Then `scp` the `.ipcontroller-client.json` file that was created with the last command to your local machine into a clean ipython profile:
    ```bash
scp remote-host:~/.ipython/profile_default/security/ipcontroller-client.json ~/.ipython/profile_default/security/ipcontroller-client.json 
    ```

3. Edit the `ipcontroller-client.json` file. Change the `"ssh": ""` line to `"ssh": "remote-host"`. 

4. Now all IPython client objects should connect to the controller on the remote machine by default.