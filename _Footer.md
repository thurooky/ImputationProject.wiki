### Appendix

Here are some trials about working on the cluster with weak network connection, I hope this may be helpful for someone who also uses the Stanford VPN from remote areas.

First, I set up a VS Code server in my path to get services on local VS Code editor.  In this way, we can easily edit text files.

Second, I used *'nohup'*  instruction to keep the computing process running. 

Third, to use Jupyter Notebook comfortably on remote PCs, I recommend to use port forwarding service to map a certain local port to an appointed port on the server, and edit the Jupyter port to be the same in the Jupyter config file. Before starting the Jupyter notebook, *'tmux'*  can be used to ensure that the Jupyter service won't be closed due to network failure.