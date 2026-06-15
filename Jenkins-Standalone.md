
### Installation of Java

Jenkins requires Java to run, yet not all Linux distributions include Java by default.

Check Compatibility : https://www.jenkins.io/doc/book/platform-information/support-policy-java/
OpenJDK: https://openjdk.org/

Update the Debian apt repositories, install OpenJDK 21, and check the installation using the following commands:

```
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
```

<img width="1169" height="202" alt="image" src="https://github.com/user-attachments/assets/ec540309-4d77-426a-bae1-219aef2fa155" />

<img width="1506" height="440" alt="image" src="https://github.com/user-attachments/assets/02262960-a935-4e42-aa60-03cfb8ebf68e" />

<img width="908" height="118" alt="image" src="https://github.com/user-attachments/assets/a6472838-650d-4287-955f-df9755b8e4d2" />


### Long Term Support release

Stable releases: https://pkg.jenkins.io/debian-stable/

```
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install jenkins
```

<img width="1489" height="481" alt="image" src="https://github.com/user-attachments/assets/84526468-ed82-4c37-9acc-e12d72fa4b70" />

<img width="1491" height="422" alt="image" src="https://github.com/user-attachments/assets/7ce83f31-386d-4b14-a686-c1bc252c0a35" />

<img width="1252" height="269" alt="image" src="https://github.com/user-attachments/assets/5dd8e03b-ed60-48c9-a043-334298acea7e" />


### Start Jenkins

You can enable the Jenkins service to start at boot with the command:

```
sudo systemctl enable jenkins
```

<img width="1298" height="95" alt="image" src="https://github.com/user-attachments/assets/af69530a-5ba3-4971-9755-5e89fe07a354" />


You can start the Jenkins service with the command:

```
sudo systemctl start jenkins
```

<img width="702" height="78" alt="image" src="https://github.com/user-attachments/assets/3f8b6ccb-e482-49c1-97ef-7413ab92fd47" />


You can check the status of the Jenkins service using the command:

```
sudo systemctl status jenkins
```

<img width="1516" height="479" alt="image" src="https://github.com/user-attachments/assets/eca942d2-ca9f-411b-aeba-8497d3380cad" />


### Post-installation setup wizard

After downloading, installing, and running Jenkins using one of the procedures above (except when installing with the Jenkins Operator), the post-installation setup wizard begins.

The setup wizard takes you through a few quick one-time steps to unlock Jenkins, customize it with plugins, and create the first administrator user through which you can continue accessing Jenkins.

### Unlocking Jenkins

When you first access a new Jenkins controller, you are asked to unlock it using an automatically-generated password.

1. Browse to `http://10.45.45.14:8080`

<img width="1516" height="479" alt="image" src="https://github.com/user-attachments/assets/73ff7c78-2837-406a-a96e-00c373529829" />

2. Copy the password and paste it to ui

```
cat /var/lib/jenkins/secrets/initialAdminPassword
```

<img width="836" height="103" alt="image" src="https://github.com/user-attachments/assets/fabaaa3b-d8f7-4c64-bbae-633e18be1cbd" />

3. Customizing Jenkins with plugins 

<img width="1689" height="952" alt="image" src="https://github.com/user-attachments/assets/db2b479f-8b97-408a-89fc-b4cbf5bd34bd" />

4. Click on Install suggested plugins

<img width="1750" height="956" alt="image" src="https://github.com/user-attachments/assets/10b93b64-b4d0-4e19-bf49-0e989c0b6965" />

5. Create First Admin User

<img width="1784" height="958" alt="image" src="https://github.com/user-attachments/assets/b642c71c-3435-46a0-8bf3-47d30a425b54" />

6. Instance Configuration

Click `Save and Finish`

<img width="1801" height="947" alt="image" src="https://github.com/user-attachments/assets/47341f50-9ade-475b-a30c-65b9c46816db" />

Click on `Start using Jenkins`

<img width="1809" height="955" alt="image" src="https://github.com/user-attachments/assets/9d67b0f4-a345-4398-8f55-d1964d64abc5" />

<img width="1795" height="901" alt="image" src="https://github.com/user-attachments/assets/0adde1d3-8ce5-4dfe-a02a-91a5fd909869" />
