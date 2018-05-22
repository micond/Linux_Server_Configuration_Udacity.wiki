# Linux Server Configuration - Udacity project
---
## Summary
Linux Server configuration to host catalog project as part of the Full Stack nanodegree program.
This tutorial will describe application hosting on AWS lightsail Ubuntu instance.

#### Resources
- [Amazon AWS Lightsail Ubuntu Linux Instance](https://lightsail.aws.amazon.com/ls/docs/getting-started/article/getting-started-with-amazon-lightsail)
-  [Git](https://git-scm.com/)
- [VirtualBox](https://www.virtualbox.org)
- [OS Linux Ubuntu](https://www.ubuntu.com)

#### Installation instructions:

- Amazon AWS 

    - Create Amazon AWS account: [Amazon AWS Lightsail account](https://portal.aws.amazon.com/) with [Ubuntu linux based instance](https://lightsail.aws.amazon.com/ls/docs/en/articles/getting-started-with-amazon-lightsail). 
    - Create new instance
    - Select instance image (Platform: Linux/Unix, Blueprint: OS only, Ubuntu)
    - Name your instance > **Create**
    - Create Static IP for your instance (in Networking Menu)
    - Name your static IP > **Create** (note your static IP, example: 18.184.238.72)
    - Configure port:

        | Application   | Protocol      | Port Range  |
        | ------------- |---------------| ------------|
        | SSH           | TCP           | 22          |
        | HTTP          | TCP           | 80          |
        | CUSTOM        | TCP           | 123         |
        | CUSTOM        | TCP           | 2200        |

     - Find your DNS address via [reverse IP lookup](https://mxtoolbox.com), Example: ec2-18-184-238-72.eu-central-1.compute.amazonaws.com


- Update Amazon AWS 
     - Connect to your AWS instance via browser in AWS instance **CONNECT** menu (Connect using SSH).
















## Links to GitHub Repository (Master Branch)
* GitHub Project Repository: [https://github.com/micond/catalog](https://github.com/micond/catalog "GitHub project repository")





## Tools / Techniques
- Python 2.7
- mysql
- VM Linux - Debian distribution

## List of Resources

- [Python](https://www.python.org/)
- [PEP8 style guide ](https://www.python.org/dev/peps/pep-0008/)
- [Postgresql](https://www.postgresql.org/)
- [Oracle - VirtualBox Linux - Debian distribution](https://www.virtualbox.org/)
- Recommended Linux Distributions [Ubuntu](https://www.ubuntu.com/) , [Mint](https://linuxmint.com/)
