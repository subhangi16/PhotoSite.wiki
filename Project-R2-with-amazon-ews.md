SECTION 1) Intro and Purpose
    The Main Purpose of the project is to Deploy the developed rails application into the AWS EC2 using docker.Docker is the used for creating packages for cross environments Another objective of this project is to learn about how to deploy applications into the cloud and also how to use docker for deployments.

Youtube link :[youtube](https://youtu.be/t7I96a024Bg)

Docker Discovery: 
       Initially , we read all the commands that are used for build the image , display the images and run the image. Later, we created id in the docker hub which only accepting the college emails. They are not sending verification code to personal emails.Later we also went through how to install docker in local system as well as in AWS EC2.We also discussed about issues that we are got while working with docker.I wrote docker file and docker-compose.yaml files where I specified all the dependencies that are required for application to run. Then I build image and pushed it to docker hub by creating a repository. I installed docker in aws ec2 ubuntu server and pulled the repository and ran the application.

SECTION 2) Demonstration of Application working
     ![](https://github.com/subhangi16/PhotoSite/blob/master/r2/1.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/2.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/3.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/4.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/5.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/6.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/7.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/8.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/9.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/10.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/11.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/12.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/13.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/14.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/15.PNG)

SECTION 3) Discussion of anything NOT working
      
      The application is fully working

SECTION 4) YouTube URL  : https://youtu.be/t7I96a024Bg

SECTION 5) Special ISSUE 1 :
      when you shut down your data is lost hence we create image so that the data is retained for that instance. 
![](https://github.com/subhangi16/PhotoSite/blob/master/r2/case1-1.PNG)

SECTION 6) Special ISSUE 2 : The solution to IP address changing is creating Elastic IPs. In EC2 we can create elastic IPs and allocate them to one instance. This way we can have the same IP even if the Instance stops or reboots.
 
![](https://github.com/subhangi16/PhotoSite/blob/master/r2/case2-1.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/case2-2.PNG)

![](https://github.com/subhangi16/PhotoSite/blob/master/r2/case2-3.PNG)