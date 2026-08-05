# jenkins-maven-tomcat-ansible
A [Jenkins](https://www.jenkins.io/) CI/CD declarative pipeline file `Jenkinsfile` that builds, tests, and then deploys a simple Java servlet to [Apache Tomcat](https://tomcat.apache.org/).

The repository includes a [Apache Maven](https://maven.apache.org/) project file `pom.xml`, and accompanying Java source code, for compiling and building a simple servlet.  It also includes an [Ansible](https://docs.ansible.com/) playbook for deploying the built servlet to a remote Apache Tomcat server. 

## Overview
I have developed (and tested) a `Jenkinsfile` that uses both Apache Maven and Ansible to build, test, and then deploy a simple "Hello World" servlet to Apache Tomcat in a CI/CD pipeline.

This project is primarily an exploration of the main features of CI/CD pipelines, and in particular, to determine ways that Jenkins declarative pipelines can use Ansible during the *deploy* phase of the pipeline.

The Java servlet code in this repository is not the primary focus of development and is just an example that has been picked at random for deployment.

## Prerequisites
In order to use these files to implement the Jenkins pipeline you will first need the following, (ideally installed on Linux):

- [x] Access to a Jenkins Controller server, (during testing version 2.568.1 of Jenkins was used).  

- [x] The Jenkins Controller should be configured with access to a recent Java JDK, (during testing OpenJDK 21.0.11 2026-04-21 LTS was used).

- [x] The Jenkins Controller should be configured with access to a recent version of Apache Maven, (during testing, version 3.9.9 was used).

- [x] Access by Jenkins to Ansible, in particular, the ability to run the `ansible-playbook` command in order to run [Ansible Playbooks](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_intro.html).  You will also need an Ansible inventory file from your environment to use with the `ansible-playbook` command, (the one included here, `inventory.yml`, is an example from a test machine and can be adapted if desired). 

- [x] Following best practice, the *build*, *test*, and *deploy* phases of the Jenkins pipeline should ideally be run on a remote [Jenkins agent](https://www.jenkins.io/doc/book/using/using-agents/) that the Jenkins Controller manages.   The agent on this server will need the same versions of Java JDK and Apache Maven as mentioned above, as well as the `ansible-playbook` command to run Ansible playbooks.  The agent could therefore run on the machine acting as the [Ansible Control Node](https://docs.ansible.com/projects/ansible/latest/network/getting_started/basic_concepts.html#control-node), (if there are no restrictions against doing so).
 
- [x] A running installation of Apache Tomcat, (during testing version 10.1.57 was used with OpenJDK 21.0.11).

- [x] It is recommended that the Apache Tomcat instance be installed on a remote server that your Ansible *Control Node* manages as an Ansible *Managed Node*.   How this is done is beyond the scope of this README, but you can find further guidance on the [Ansible documentation](https://docs.ansible.com/) web site.

- [x] Access to the files in this repository from Git.  If they're being copied to your own (public or private) Git repository then the [credentials](https://www.jenkins.io/doc/book/using/using-credentials/) to that repository will need to be set up first on the Jenkins Controller.



## Deploying the Pipeline in Jenkins

1. Logon to the Jenkins Controller.

2. On the main Jenkins dashboard, click **Add New Item**, choose a name, and select **Multibranch Pipeline**.

3. Under **Branch Sources** select **+ Add source** and choose Git (or GitHub as appropriate) and enter the repository details (including the stored Credentials set up earlier).

4. Under **Build Configuration** set **Mode** to **Jenkinsfile** and ensure **Script Path** is to the location of the `Jenkinsfile` in the root of the repository.

5. Click **Save**.  Jenkins will then automatically perform an initial branch indexing scan.  It will discover all branches containing a `Jenkinsfile` matching the script path and create a sub-job for each one automatically, (in our case there is only one branch `main`, so it will just find that).  If successful, the console output should eventually show:

    ```
	Finished: SUCCESS
	```
	
6. You can now run the pipeline.  

    If it successfully reaches the `Deploy` stage, you'll be prompted to proceed with a message in the console:

    ```
	Do you want to deploy to Tomcat?
	Proceed or Abort
	```
    Click on either **Proceed** or **Abort** to continue.

	
7. If deployed successfully to Tomcat, the application should then be accessible with a URL like the following, `http://<TOMCAT_HOST>:<TOMCAT_PORT>/hello/hello` (or `https//...` if the Tomcat is configured to use SSL).



## Tips on using Jenkins with Ansible
If Jenkins is configured to run as a user called `jenkins`, say, and Ansible is configured to run as a different user called `ansible`, say, on the same machine, then it was found necessary to give the `jenkins` user `sudo` privileges to run Ansible commands as the `ansible` user.  

You can do this by creating a file (as `root`) called `/etc/sudoers.d/jenkins-ansible` with the following contents (all on a single line):

`jenkins ALL=(ansible) NOPASSWD: /usr/bin/ansible-playbook, /usr/bin/ansible`


### Further Notes:
This project will be developed further and more features expected to be added later.
