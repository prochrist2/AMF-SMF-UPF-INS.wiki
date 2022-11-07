uname -r
modinfo i40e
modinfo iavf
tar xvf i40e-2.10.19.82-3.10.0-862.11.6.link.tar -C /
depmod
dracut -f 
init 6
uname -r
modinfo i40e
modinfo iavf



