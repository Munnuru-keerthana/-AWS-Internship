# INTERNSHIP DAILY REPORT

## Day 12 – Docker Image Management and Push

**Student ID:** STU-00043

---

## 1. OBJECTIVE

To understand Docker image management and the process of sharing container images through Docker Hub. To log in to Docker Hub from an AWS EC2 instance, tag and push the custom `workshop:v2` image, pull the image back from the repository, and practise removing local Docker images safely.

---

## 2. TOPICS COVERED

### 1. Docker Images
A Docker image is a read-only template used to create Docker containers. It contains the application and the files or dependencies required to run it. Images can be stored locally or shared through a container registry such as Docker Hub.

### 2. Docker Hub
Docker Hub is an online registry used to store, manage and share Docker images. A repository is created under a Docker Hub account to keep related images. In this practical, the repository `24881a05gl/workshop` was used for the workshop application image.

### 3. Docker Login
The Docker login command authenticates the terminal with a Docker Hub account. After entering the account credentials, the message "Login Succeeded" confirms that authentication was successful. This allows the user to push images to repositories they have permission to access.

### 4. Docker Image Tags
A tag is used to identify a particular version of an image. The local image `workshop:v2` was tagged with the full Docker Hub repository name `24881a05gl/workshop:v2`. This gives Docker the destination name to use when pushing the image.

### 5. Pushing Images to Docker Hub
The `docker push` command uploads an image from the local machine to a Docker Hub repository. Docker transfers the required image layers and displays a digest when the push is completed. The `workshop:v2` image was successfully pushed to the account repository.

### 6. Verifying a Docker Hub Repository
After pushing the image, the Docker Hub repository page was opened in a browser. The repository name and the `v2` tag were checked to confirm that the image was available online. This verification helps ensure that the image was uploaded to the correct account and repository.

### 7. Pulling Images from Docker Hub
The `docker pull` command downloads an image from a remote repository to the local EC2 instance. The image `24881a05gl/workshop:v2` was pulled and then checked using the `docker images` command. Pulling an image downloads it locally; it does not start a container.

### 8. Removing Docker Images
The `docker rmi` command removes a local Docker image or tag. If a container is using an image, Docker may prevent the image from being deleted until that container is stopped and removed. Removing a local image does not delete the copy stored in Docker Hub.

### 9. Listing Image IDs for Cleanup
The `docker images -q` command displays only image IDs, which can be passed to other Docker commands. The normal `docker images` command displays a formatted table, so passing its complete output directly to `docker rmi` can cause invalid-reference errors. The image IDs should be used for bulk removal.

---
## 3. PRACTICAL IMPLEMENTATION

### Screenshot 1 – Connecting to the AWS EC2 Instance

Git Bash was used to connect to the Ubuntu-based AWS EC2 instance through SSH with the private key file. After the connection was established, the terminal displayed the Ubuntu system information and the workshop application directory.

**Command:**
```bash
ssh -i "k.pem" ubuntu@ec2-3-25-152-93.ap-southeast-2.compute.amazonaws.com
```

<img width="938" alt="Screenshot 1 - EC2 Connection" src="https://github.com/user-attachments/assets/02f57a1a-4148-413d-b764-999f01f3950c" />

---

### Screenshot 2 – Opening the Docker Hub Account

The Docker Hub account was opened in a web browser. The signed-in account name, `24881a05gl`, was checked before working with the workshop image repository.

<img width="938" alt="Screenshot 2 - Docker Hub Account" src="https://github.com/user-attachments/assets/d45e68ae-8f16-436d-a878-337d7d2a1fc2" />

---

### Screenshot 3 – Logging In to Docker Hub

The Docker Hub login command was executed from the EC2 terminal. After the account password was entered, the terminal displayed "Login Succeeded", confirming successful authentication.

**Command:**
```bash
docker login -u 24881a05gl
```

<img width="938" alt="Screenshot 3 - Docker Login" src="https://github.com/user-attachments/assets/8a110961-3c8e-4458-834e-f7591dc2864e" />

---

### Screenshot 4 – Checking Images and Tagging the Workshop Image

The available local Docker images were listed. The `workshop:v2` image was identified and tagged with the Docker Hub repository name. The screenshot also shows the Docker permission message from an attempt made without sudo, followed by the image list and successful tagging command.

**Commands:**
```bash
sudo docker images

sudo docker tag workshop:v2 24881a05gl/workshop:v2
```

<img width="938" alt="Screenshot 4 - Docker Images and Tagging" src="https://github.com/user-attachments/assets/62e1281b-065e-4847-bcf1-72352972216b" />

---

### Screenshot 5 – Pushing the Image to Docker Hub

The tagged image was pushed to the Docker Hub repository. Docker processed the image layers and displayed the digest for the v2 image. This output confirmed that the image push was completed successfully.

**Command:**
```bash
sudo docker push 24881a05gl/workshop:v2
```

<img width="938" alt="Screenshot 5 - Docker Image Push" src="https://github.com/user-attachments/assets/5755c7f2-92a4-48d1-b0b8-9185b4b6cb61" />

---

### Screenshot 6 – Verifying the Docker Hub Repository

The Docker Hub account repository page was opened in the browser. The repository named `24881a05gl/workshop` was visible, confirming that the workshop image repository was available under the correct account.

<img width="938" alt="Screenshot 6 - Docker Hub Repository" src="https://github.com/user-attachments/assets/d8d6ccb5-aeb2-40c4-9f7e-4f649883bfc3" />

---

### Screenshot 7 – Checking the Repository Tag and Pull Command

The workshop repository page was opened and its `v2` tag was displayed. The pull command shown on the page was used as the command for downloading the image from Docker Hub to the EC2 instance.

**Command:**
```bash
sudo docker pull 24881a05gl/workshop:v2
```

<img width="938" alt="Screenshot 7 - Docker Hub Tag" src="https://github.com/user-attachments/assets/f5119a72-08fb-40f3-aef0-8b941b04f76c" />

---

### Screenshot 8 – Removing the Local Workshop Image

The local Docker images were listed before removing `workshop:v2`. The image was then removed from the EC2 instance. The remaining image list showed that the local `workshop:v2` image was no longer present. This operation did not delete the image from Docker Hub.

**Commands:**
```bash
sudo docker images

sudo docker rmi workshop:v2

sudo docker images
```

<img width="938" alt="Screenshot 8 - Removing Local Image" src="https://github.com/user-attachments/assets/db836986-9840-4d81-9381-9c8768da2646" />

---

### Screenshot 9 – Pulling the Image Again from Docker Hub

The `workshop:v2` image was downloaded again from the Docker Hub repository. The pull output showed the image layers being retrieved and reported "Downloaded newer image". The final image list confirmed that `24881a05gl/workshop:v2` was available locally.

**Commands:**
```bash
sudo docker pull 24881a05gl/workshop:v2

sudo docker images
```

<img width="938" alt="Screenshot 9 - Pulling Docker Image" src="https://github.com/user-attachments/assets/12ef782b-25bb-4da3-9002-8a0834cd1809" />

---

### Screenshot 10 – Attempting to Remove Images Using the Images Command

An attempt was made to run `docker rmi` with the complete output of `docker images`. Docker displayed invalid-reference errors because the formatted table contains headings and other columns rather than only image IDs. A container conflict was also reported for an image in use. The correct approach is to use image IDs with the `-q` option and remove dependent containers when required.

**Commands:**
```bash
sudo docker rmi $(sudo docker images)

sudo docker rmi $(sudo docker images -q)
```

<img width="938" alt="Screenshot 10 - Docker Image Cleanup" src="https://github.com/user-attachments/assets/95140abf-9b3c-4bac-bd3a-ebafc6da1343" />

---

## 4. KEY LEARNINGS

- Understood how to view Docker images and identify them by repository name, tag and image ID.
- Learned how to log in to Docker Hub from an AWS EC2 terminal.
- Practised tagging a local Docker image with a Docker Hub repository name.
- Learned how to push an image to Docker Hub and pull it back to the EC2 instance.
- Understood the difference between removing a local Docker image and deleting an image stored in Docker Hub.

---

## 5. FINAL OUTCOME

Successfully connected to the AWS EC2 instance, logged in to Docker Hub, tagged the local image as `24881a05gl/workshop:v2`, and pushed it to the Docker Hub repository. The repository and v2 tag were verified in the browser. The local image was removed and downloaded again using the Docker pull command. The practical also covered Docker image listing, image cleanup and the use of image IDs for removal.

---
