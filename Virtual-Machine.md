We provide a VM appliance whose environment has been set up (exception: IntelliJ go plugin isn't installed), including necessary dependencies and IDEs.  
To use it, please follow the steps listed below.

1. Download and install VirtualBox from [here](https://www.virtualbox.org/wiki/Downloads).
1. Download and install Vagrant from [here](https://www.vagrantup.com/)
1. Download [Vagrant file](../blob/master/vagrant/Vagrantfile) to a directory.
1. Open a terminal, and go to that directory.
1. Download and provision the VM
    ```
    vagrant up
    ```
    It will take quite a long time, you can take a rest and drink a cup of coffee.  
    It will launch a VirtualBox VM. But do not interact with the VM until the command above finishes.  
    If you see an error message on Windows like below
    ```
    VBoxManage.exe: error: VT-x is not available (VERR_VMX_NO_VMX)
    ```
    , it's because you have enabled Hyper-V (see details [here](https://www.reddit.com/r/Windows10/comments/52diie/why_does_enabling_hyperv_disable_vtx_and/)). You can follow the solutions [here](https://vispad.blogspot.com/2018/12/vagrant-up-vboxmanageexe-error-vt-x-is.html).
1. Once done, you can log in to the VM with username "vagrant" and password "vagrant".
1. The source code should have been downloaded in your home directory. IDE and other tools should also have been installed.    
1. If you no longer need the VM, you can use this command to destroy it:
    ```
    vagrant destroy
    ```
