# Getting Started with Endar

Welcome to Endar! This guide will help you quickly set up the server, deploy agents, and create your first compliance policy. Note that these instructions are for a quick start and are not suitable for production deployments. For production use, we highly recommend configuring a load balancer with TLS in front of the Endar server.

##### **Prerequisites**

- Python 3.8+
- Docker
- Docker Compose
- Git

⚠️ Notice: Endar is currently only supported on Debian and Ubuntu. Support for other operating systems may be added in future releases.

---

## Setting Up the Server with Docker

Follow these steps to set up the Endar server:

1. Clone the repository:
   ```bash
   git clone https://github.com/queball1999/endar.git
   cd endar
   ```
2. Build the Docker image:
   ```bash
   docker build --tag endar_server .
   ```
3. Enable database setup and start server:
   ```bash
   export SETUP_DB=yes;docker-compose up -d
   ```

The server should be running on `http://<your-ip>` or `http://localhost`
 
The default email/password is `admin@example.com / admin`

##### Setting up the agents
You can download the exe from the [releases page here](https://github.com/queball1999/endar/releases). The agents (Windows, Linux, MacOS) connect to the server. Before you deploy the agents, you need the registration token and the server address. The registration token can be found in the Endar server at this URL `http://<your-ip>/settings`

###### Deploy Windows agent
```
# documentation coming soon!
```

###### Deploy Linux agent
```
# may have to run chmod +x endar.exe
./endar.exe --key <registration-token> --server http://<your-ip>
```

###### Deploy MacOS agent
```
./endar.exe --key <registration-token> --server http://<your-ip>
```

### Creating your first policy
We are going to create a policy and attach a very simple compliance task. In this task, we are going to check if a file exists and if it does not, we will create it. It will run every 300 seconds (5 minutes) and enforce the compliance. This compliance task will be a bash script so make sure you have a linux agent ready to go. 

1.) In the Endar server, go to `Compliance` and select "New".  
2.) View the image below as a reference but we will need to fill in the Validation and Enforcement sections  
3.) Under Validation, the command will be `/bin/bash {file}`, the URL will be `https://raw.githubusercontent.com/queball1999/endar/main/tools/demo-scripts/check-for-file.sh` and the filename extension is `sh`  
4.) Under Enforcement, the command will also be `/bin/bash {file}`, the URL will be `https://raw.githubusercontent.com/queball1999/endar/main/tools/demo-scripts/create-file.sh` and the filename extension is `sh`  
5.) Select `Save` and also make sure the button toggles are enabled  

Create the compliance task          |
:-------------------------:|
![](https://github.com/queball1999/endar/blob/main/img/snip-1.PNG)  |

Next, we are going to add the compliance task to a policy.  

1.) Select `Policies` and `New` (give it a name)  
2.) Edit the policy and select the check box of the compliance task to enable it (see figure below)  

Add the compliance task to the policy          |
:-------------------------:|
![](https://github.com/queball1999/endar/blob/main/img/snip-2.PNG)  |

Lastly, we are going to add our policy to the default group.  

1.) Head over to `Groups` and `View` the default group  
2.) In the dropdown, select the policy you created and click `Save`. See figure below

Add policy to the default group          |
:-------------------------:|
![](https://github.com/queball1999/endar/blob/main/img/snip-3.PNG)  |

All done! Now your agent will execute this compliance task and send the results. You can view the results by going to `Agents`, selecting your agent, and then clicking the `Compliance` tab on the left.