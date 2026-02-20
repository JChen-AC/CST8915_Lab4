# CST8915 Lab 4: Full-stack Cloud-native Development: Introduction to Docker

**Student Name**: Joshua Chen

**Student ID**: 041280453

**Course**: CST8915 Full-stack Cloud-native Development

**Semester**: Winter 2026

---

## Demo Video

https://youtu.be/_E9iBUREDVE

---

## Technical Explanations

### What are the main differences between a Docker image and a Docker container?

The main difference between a Docker Image and a Docker Container is that the Docker Image is a read-only file, while the Docker Container is a virtual environment. The Docker Image is the instructions on how to create a Docker Container. It is a read-only file that contains the dependencies, environment, and the application itself, making it very easy to share the container with others. Since you only need to share the image to have a working container. A Docker image is also able to create multiple containers, which Docker Containers cannot do. A Docker Container is a running virtual environment that the developer can manipulate and use. They can start, stop, and restart the container as well as edit the application.  

### Explain how Docker's layered architecture improves efficiency.

Docker’s layered architecture improves the efficiency of deploying and storing Docker Containers. It achieves this by sharing layers, allowing the Docker engine to reuse pre-existing layers that have already been cached, rather than creating new ones. This saves time because it eliminates the need to rebuild these layers, and it saves space because there is no duplication. It does this by comparing the layer and the cached ones to determine if the layer already exists. By sharing layers, it removes duplicate layers by reusing pre-existing ones, thereby increasing the efficiency of deploying and storing the container. 

### Why does each container get its own writable layer?

The reason that each container gets its own writable layer is due to the shared layer architecture, and that each layer is read-only. Docker containers have a shared layer architecture, meaning if two containers require the same layer, they will share it. This causes problems if a developer wants to edit a container; if the developer edits the shared layer, that change will affect all containers that share the changed layer. This is why each layer is read-only, so no changes can be made, and it is also why each container has its own writable layer. As the writable layer acts as an independent layer that can be edited and isolates the changes from all the other containers. Since this layer is only used by the container owning it, any changes made to it will stay in that container and not spread to other containers. A clear example of this is scaling a service through containers. Scaling a service using containers means creating multiple containers from the same image, meaning that they would all share all their layers. So, without the writable layer, any changes made to even the highest layer would affect all the other containers. 

### What are the benefits of using Docker Compose over running containers individually? 

The benefits of using Docker Compose are simplicity and speed. Docker Compose allows for the creation and management of multiple containers using a single script. These containers then act as a group, allowing them to be managed together; they can be started or taken down together with a single line. Meanwhile, if you had to do it individually, you would need to deploy each container separately and then manage each one individually. This takes a lot of time and effort to manage all the containers, especially if the service has hundreds of containers. By using Docker Compose, you only need a single command to create all the containers automatically and manage them all by referencing their group, saving a lot of time and effort. Additionally, Docker Compose makes it easier to share systems because the person who received the share script can deploy the whole system in one go. If they had to deploy it manually, it would take a lot longer and be more error-prone, as they would have to ensure that they did not forget to deploy any container. And it ensures that the system is identical and that the new receiver can use it right away.   

---