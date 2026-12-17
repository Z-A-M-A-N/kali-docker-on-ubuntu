```sudo apt update && sudo apt install -y docker.io```   
```sudo docker run -it --name kali-term kalilinux/kali-rolling /bin/bash```
```sudo docker start -ai kali-term```

exit kali: ```exit```  
in kali: ```sudo docker start -ai kali-term```

---

```find /usr/lib/llvm-21 -type l -delete```  
```rm -rf ~/.msf4/bootsnap* && msfconsole```
