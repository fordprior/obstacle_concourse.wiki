# learnings
stuff that I learned along the way

## learning #1: I must either learn BOSH or hack around it
at the time of writing, BOSH is the only production method for deploying, upgrading, scaling Concourse to AWS. so that means I have to learn BOSH.
* womp womp BOSH doesn't work on Windows (so I can't start out by deploying from my machine to AWS, which would be nice)
* this means I'll have to configure BOSH on an linux-based EC2 instance or on a vagrant VM, then deploy from that instance to my ALB

## learning #2: BOSH CLI v2 != BOSH CLI v1
* the newer BOSH CLI v2 is a totally different animal than the older version, which is Ruby-based and doesn't follow many of the commands of v2 like sit, heel, and `create-env`. So if you're installing the `bosh_cli` rubygem you're doing it all wrong.

## learning #3: You can't deploy locally with Concourse on Windows
To avoid Windows, I tried a couple of things. First, I looked at Vagrant but honestly wanted to avoid my Windows machine altogether. So instead I tried running it all on EC2. Alas, running virtualbox on aws EC2 is a neat idea (called "cascading") but it's not possible. The reason is that virtualbox (or any modern hypervisor) is hardware-assisted meaning it needs to run on bare-metal processes and instruction sets, but AWS doesn't allow this for a couple possible reasons I can think of:
* security (letting people reach their dirty little fingers into the underlying hypervisor is dangerous)
* operational (it would be a headache for AWS to manage all the traffic coming from the x VM IP's routing through each instance)
* business (the reason that EC2 allows a gillion machine OS's is to solve this exact problem. just launch a new instance, dude), I ran into 

So I was back to Vagrant, which the BOSH website said was discouraged but still supported. So after spending an afternoon getting it set up, I ran into an error and reached out to the BOSH slack group, who collectively informed me that running Vagrant on Virtualbox then installing Virtualbox on my Vagrant VM wouldn't work. That is, you can't execute `bosh create-env concourse-lite.yml`( which uses virtualbox) on a Vagrant VM that is, itslef, running on Virtualbox. Reason? Virtualbox doesn't supported nested virtualization, they said.

So, that leaves a single option for Windows 7 users who want to try out Concourse: use Vagrant to run a VM, then deploy using BOSH to a cloud provider like AWS. Local deploys will not work because Concourse requires BOSH, and BOSH doesn't like Windows.

## learning #4: Wait...you don't need BOSH to play with Concourse
Yep, I know. Contrary to the above statement. But here's the catch: you DO need BOSH, but there are some open-source libraries and tools that abstract BOSH for you. Yay! 

## learning #5: Not everyone uses Dockerfiles
This was mind-blowing to me, but the CentOS special snowflakes like building their images using a tool called `s2i`, which basically means they take some base image and then build the components from the source code. So you can't just `docker build` the image normally. For example, I wanted [this](https://hub.docker.com/r/centos/ruby-24-centos7/) docker image, but while `docker pull centos/ruby-24-centos7` was technically available (honestly I'm still not sure what this did), the docker command expected arguments, like this: 
    > s2i build https://github.com/sclorg/s2i-ruby-container.git --context-dir=2.4/test/puma-test-app/ rhscl/ruby-24-rhel7 ruby-sample-app
    > docker run -p 8080:8080 ruby-sample-app

See how it's pointing to a base GitHub repo (`s2i-ruby-container.git`) and expecting a `--context`, the Docker image name, and an additional parameter for the kind of build you want (in this case `ruby sample app`)? ALL before actually running it. I tried digging into the `s2i-ruby-container.git` code but it was just too complicated for me. And while it was easy to fork the repo, change the sample app to it met Greg's weird specs, then build and push to Docker Hub for use in my pipeline, this process was too tedious. So I abandoned all of this and just build the image myself. 

## learning #6: Using open-source stuff is sketchy with Docker
I didn't really want to learn `rvm`, the preferred Ruby version manager for CentOS and the only way to install _any_ version, even if you just need 1 single installation. So I looked for some images on Docker Hub to use, and a user named `drecom` had a bunch. But drecom's image was `FROM` another drecom image, and drecom is some random "web service provider of social gaming applications and Internet marketing solutions in Japan". 🤔 No offense, but I just didn't trust them, but it made me really consider the implications of using open-source, and how it could so easily feed up into production systems if people aren't careful. Because in theory, if drecom uses a crap password and a hacker slips a `RUN curl -L <a nasty worm> /usr/local/bin` into the Dockerfile, and my containers build fresh, I could be putting some nasty shit into my production systems. I could go on, but you get the point. So I ended up just taking drecom's code and copying it into my own Dockerfile.

## learning #7: Vito the concourse man is very nice, helped me learn, and welcomed my feedback on the docs.
