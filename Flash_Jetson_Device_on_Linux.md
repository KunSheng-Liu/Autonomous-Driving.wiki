# AGX Flashing

---

## Nvidia SDK Manager

1. Install on the PC ([Link](https://developer.nvidia.com/drive/sdk-manager))
2. Launch SDK Manager
    
    ```bash
    sdkmanager
    ```
    
    ![SDK_Manager](Figures/SDK_Manager.png)
    
3. Choose the device and Jetpack version
    
    ![Choose_Device](Figures/Choose_Device.png)
    
    ![Choose_Jetpack_Version](Figures/Choose_Jetpack_Version.png)
    
4. Choose Components
    
    ![Choose_Components](Figures/Choose_Components.png)
    
5. Connect to the device and config as the picture
    
    ![Connect_to_Device](Figures/Connect_to_Device.png)
    
    - Note: the device should be in `Recovery Mode`, if not,
        1. Shut down the device `sudo reboot`
        2. Hold the power and refresh buttons at the same time
        3. Wait for SDK Manager to detect
            
            ![Choose_Recovery_Device](Figures/Choose_Recovery_Device.png)
            
6. Wait for flashing (Fig. 1) until SDK Manager asks for connection again (Fig. 2)
    
    ![Flashing](Figures/Flashing.png)
    
    ![Config_IP.png](Figures/Config_IP.png)
    
7. Log in the device through the above password, and set up ethernet
    
    ![Login.png](Figures/Login.png)
    
    ![Set_IP_1.png](Figures/Set_IP_1.png)
    
    ![Set_IP_2.png](Figures/Set_IP_2.png)
    
8. Back to SDK Manager on PC, enter the IP then keep waiting for installation
    
    ![Apply_IP.png](Figures/Apply_IP.png)
    
    ![Link_up.png](Figures/Link_up.png)
    
    ![Flashing](Figures/Flashing.png)
    
9. Finish 
    
    ![Finish_Flash](Figures/Finish_Flash.png)
    

## Jetson Status

---

```bash
sudo apt-get install python3-pip
sudo pip3 install -U jetson-stats
sudo reboot
jtop
```

## Setup for Git

---

1. Generate ssh key
    
    ```bash
    ssh-keygen -C "AGX@kunsheng-Lab"
    ```
    
2. Copy the public key
    
    ```bash
    cd ~/.ssh/
    cat id_rsa.pub
    ```
    
    ![Get_SSH_key](Figures/Get_SSH_key.png)
    
3. Post to GitLab
    
    ![Add_SSH_key](Figures/Add_SSH_key.png)
    
4. Setup GitLab config
    
    ```bash
    cd ~/.ssh/
    touch config
    vim config
    ```
    
    ![Set_config](Figures/Set_config.png)
    
5. Setup Git config
    
    ```bash
    git config --global user.name KunSheng
    git config --global user.email m11007412@mail.ntust.edu.tw
    ```
    

## Visual Code

---

```bash
wget http://update.code.visualstudio.com/1.65.2/linux-deb-arm64/stable
sudo dpkg -i stable
```