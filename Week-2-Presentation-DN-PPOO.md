### Project Details, Guidelines, and Information
Current Home Page
<img width="1439" alt="image" src="https://user-images.githubusercontent.com/89223703/158894872-8ea144bf-b270-49eb-a17e-ed57ddb430fa.png">
Other Pages:
* Wireframe Sign-In
  * ![Wireframe Sign-In](https://user-images.githubusercontent.com/89223703/158897129-34b3c8e7-514c-4ec0-b7e5-392c2c6e4963.png)
* Wireframe Calendar/Event page
  * ![Wireframe - Get involved_ Calendar](https://user-images.githubusercontent.com/89223703/158898667-7434bfcf-8d9a-4c56-a2f7-2f626b0b66d7.png)
* Wireframe About club leadership page
  * ![Club leadership wireframe](https://user-images.githubusercontent.com/89223703/160060356-48b9133b-3065-46ce-aa69-fde5fbfa4449.png)
* Project Key Workflow
*  ![image](https://user-images.githubusercontent.com/60992581/160067978-78ed03b1-e9b2-4136-978a-4fbb1130e2a1.png)

#### Information
The club Project Protect Our Ocean has tasked us with creating a website to help their cause. We will create a website that acts as a home site for them, and help them spread information to more audiences. Our project ideas and plans include deployment of our website, utilizing all requests from our sponsor (leaders of the club Project Protect Our Ocean), and adding in technicals that can be easily implemented and read by users. Specifics include pages that allow users to learn more about oceans, oceanagraphy, the current state of our oceans, and what they can do to contribute, donate, or join the club.
#### Sponsor - DNPPOO Club President
Our sponsor has talked to us about what he wants. These meetings are further detailed in future progress and review. We are still deciding the license with him as he has not told us for sure what he wants yet. We have pointed towards the GNU GPLv3 license, but he has not given us the okay to use this license. We are waiting for them to tell us what license they want for sure.

### Technical Ideas
* MVC of a database for all club members
* When members sign up to be a member, we will collect their data and store it in a databsae
* They can use that data to log in as the member and officers can have special log in accomadations
### Data and any Data Privacy or Security needed
* We plan to make it so that only certain logins will be able to see certain databases and lists
* We are unsure as to how exactly this will happen, but things such as email information, passwords, and usernames, will be hidden for all users except for certain ones that come to the website. Only the club president will be given access to this information, through his account which upon signing in will allow him to access more on the website.

# Our website hosting plan
### Our website will be run on Amazon Web Services. What is detailed below is the plan for hosting.
1. Choose an Amazon Machine Image (AMI)Cancel and Exit
    - Ubuntu Server 20.04
2. Choose Instance Type
3. Launch and assign a key pair
4. Setup Virtual environment and clone code from GitHub
    - *Activate virtual environment prior to updating packages
    - *Verify Python virual environment and package dependencies, if it fails pip install dependency
5. Test Python + Gunicorn run in browser
6. Build Gunicorn configuration file
7. Build Nginx configuration file
8. Validate Gunicorn configuration file and enable service permanently
9. Validate Nginx configuration file and enable service permanently
10. DNS, prepare Internet to route to Nginx server
    - Freenom -> register IP to domain, Port forward
11. Prepare Nginx configurations for HTTPS
    - Certbot