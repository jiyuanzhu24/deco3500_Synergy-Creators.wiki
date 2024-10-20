# Design Process Overview# 
## 1. Summary
### 1.1 Conference Poster & Promotional Material: 
Poster Link: https://drive.google.com/file/d/1KvAmI0N5MW2h3H0ExRFtNzqkTXcaFP23/view?usp=sharing
Promotional Material Link:
(1)Brochure:https://drive.google.com/drive/folders/1BVe-lXDNj7F0LhRBIM24B66zo3QXfcVp?usp=drive_link
(2)Website:https://lifus-stupendous-site.webflow.io/
Prototype Figma Link:https://www.figma.com/design/cv24Hya80C7FA7EDoRDmZ6/Untitled?node-id=0-1&node-type=canvas&t=JHMjNTFG9hrOT4zo-0[8]
（I used the structure of the Webflow website）
Final Project Link：https://k2222350743-e7923fb80adb.herokuapp.com/garden_page.html

## 1.2 Problem Space
The Problem Space for our domain, local garden management, focuses on the high costs and long timeframes in garden design, with limited user involvement and poor communication between garden owners and designers. Users lack active participation, and communication is inefficient. "Garden Craft" addresses these issues by offering a collaborative platform where users can upload garden photos, create 3D models, and work together to design gardens, improving engagement and reducing costs.
## 1.3 Project Overview
We created a collaborative garden design website where users can upload photos of their gardens and generate 3D models using Unity3D. Multiple users can freely move, add, or remove elements in the model, collaborating and learning from each other to design their ideal gardens. This platform encourages active participation and fosters a community-driven approach to garden design.
# 2. Research & Insights
## 2.1 Observational Study
In the observation phase, we found that garden enthusiasts and local owners face challenges in remote collaboration, resource access, and layout visualization, highlighting the need for a platform with integrated social and mobile features.
## 2.2 Interview
The interviews highlight common gardening challenges, including pest control, weed management, and lack of design experience. While respondents enjoy gardening activities, they mostly rely on online resources. Collaboration with neighbors is rare but appreciated for knowledge exchange. Many are interested in smarter, more organized garden layouts, and some envision automated maintenance or AI-driven garden management for greater efficiency and aesthetics.
## 2.3 Literature Review
Key technologies in landscape design include virtual reality (VR) for real-time interaction, GIS for terrain and ecological analysis, and 3D modeling for digitizing designs. Collaborative tools like “Meals for Monsters” and multi-user VR systems enhance design collaboration.
## 2.4 Other Research
In addition to observation, interviews, and literature research, we also conducted brainstorming sessions, created Mind Maps, and employed methods such as probes and focus groups.
### (1)In this phase, the team generated a wide range of ideas to explore potential solutions without focusing on specific constraints, encouraging creativity and innovation.
![image](https://github.com/user-attachments/assets/893be1f1-b177-40de-b249-1807559a31d1)
### (2)Mind maps were used to visually organize and connect different ideas, helping the team structure their thoughts and identify key concepts for further development.
![image](https://github.com/user-attachments/assets/f9b1b45b-a276-4173-8437-d76ac16fc4b8)
### (3)Probe data shows that users need features like watering reminders, fertilizer suggestions, and accessible gardening knowledge. They value social sharing of garden photos and interactions with neighbors. Time management tools, such as task lists, are important for busy users, while older users prefer simple, intuitive interfaces. Community interaction and plant exchange features are also seen as enhancing user engagement.
### (4)The focus group study concludes that users prefer a simple, intuitive interface for participating in virtual garden displays, product trading, community interaction, and competitions, emphasizing ease of uploading and browsing garden information.


# 3. Design Process & Activities
## 3.1 Design Process
In our project, we followed a complete design process. First, after brainstorming and discussing with the tutor, we identified our project domain. We then conducted a series of user research activities, including observation, interviews, probes, and focus groups. This was followed by creating low-fidelity sketches, iterating step-by-step into high-fidelity prototypes, and finally developing the web prototype. Usability testing and the Trade Show were conducted as the final stages.
## 3.2 Low-Fidelity Sketches
Below are our early low-fidelity wireframe sketches, which roughly showcase our basic features:
![dd497e8dcc7b34359d66956cafd6b7f](https://github.com/user-attachments/assets/de6fae2b-5162-484a-9499-d12019d2666b)
## 3.3 Mood Board
![Moodboard (1)](https://github.com/user-attachments/assets/224f361c-2540-45f8-9fd2-82ee66d5b0da)

# 4. Prototyping & Iterations
## 4.1 Medium- to High-Fidelity Prototype
![屏幕截图 2024-10-21 001708](https://github.com/user-attachments/assets/e4b61922-957f-4945-bece-798d95f23550)
![屏幕截图 2024-10-21 001629](https://github.com/user-attachments/assets/f1096b9d-c286-4ff5-8123-1d8ab94dbde9)
## 4.2 Web Prototype
Below are some screenshots of our final web project, and the limitations of the prototype are due to technical reasons, where many features can only be simulated and cannot be fully realized in practice.
![image](https://github.com/user-attachments/assets/7ae39982-c941-435c-b2ed-d873064402df)
![image](https://github.com/user-attachments/assets/69caa258-6029-405b-8d8b-ea8d256620b5)
![image](https://github.com/user-attachments/assets/9310e6b2-8035-40a6-80e2-ed5841030406)
![image](https://github.com/user-attachments/assets/e465dd1a-2bed-4b82-90fe-9f31f841a9b6)
## 4.3 Web Design Process
In the web design process, I used HTML, CSS, and JavaScript to build responsive pages, ensuring compatibility across devices. I referenced the HTML5 UP website for design inspiration in color schemes and layout.[7] Backend functionality, including user login and comments, was developed using Node.js, MongoDB, and Unity3D WebGL. Google Maps API was integrated to display nearby garden stores, improving tool access, while Heroku hosted the site. Multiplayer functionality was planned but postponed due to technical challenges.

# 5. Ethical Considerations
## 5.1 Risk of information leakage
In the webpage, our team used a map design, which requires reading the user's location information and then transmitting it to the map. There is a risk that the user's location information will be leaked, which may endanger the user's safety.
## 5.2 The risk of maliciously modifying the work of others
In our group's design, users can collaborate on garden design, which involves the risk that someone will maliciously destroy the design being designed or completed by others. This risk is huge, not only will it destroy the designer's possibility of continuing to use the webpage, but it may also make the user who uploaded the garden feel worried and reduce or cancel the possibility of using the webpage.
## 5.3 The risk of malicious comments
In the user comment area, any visitor or user can freely post their comments on the garden. However, there are actually moral risks such as malicious comments, wanton insults, personal attacks, etc. These inappropriate comments will lead to the fall of this comment section, resulting in a decrease in the website usage rate of users or visitors.

# 6. Conclusion & Future Directions
Our project followed a systematic design process, ultimately developing a functional collaborative garden design platform. Based on early research and iterative prototyping, the final product improved user engagement and design efficiency. In the future, we plan to further enhance social collaboration features and integrate AI tools to improve design suggestions and automate maintenance tasks.

# 7. Team Contributions
### (1) Lifu Zhan, the team leader, coordinated tasks, schedules, and led the development of prototypes and promotional materials, also organizing user testing.
### (2) Jiyuan Zhu focused on technical development, including front-end, back-end, and creating 3D mini-games.
### (3) Yinao Yan contributed through research, competitive analysis, and user scenario design.
### (4) Mingkai Lu supported team organization, brainstorming, and user testing, ensuring the final product met user expectations.
### (5) Wei Shao played a key role in core functionality design, user research, and feature optimization based on deeper user insights gathered through interviews and probe surveys.

# Reference
### [1]Zhang, X., Song, Y., & QuanQi, S. (2021). Virtual Reality Design and Realization of Interactive Garden Landscape. Complexity, 2021https://doi.org/10.1155/2021/6083655
### [2]Chen, S., & Wang, X. (2022). Three-Dimensional Simulation Garden Landscape Design Method Based on Virtual Simulation Technology. Wireless Communications & Mobile Computing (Online), 2022https://doi.org/10.1155/2022/4804256
### [3]Shen, D. (2023). Application of GIS and Multisensor Technology in Green Urban Garden Landscape Design. Journal of Sensors, 2023(1). https://doi.org/10.1155/2023/9730980
### [4]Olinsky, S., Desai, P. M., Heitkemper, E., Turkay, S., Mitchell, E. G., Mamykina, L., & Hwang, M. (2021). Meals for Monsters: a Mobile Application for the Feasibility of Gaming and Social Mechanisms. In CHI Conference on Human Factors in Computing Systems Extended Abstracts (CHI ’21 Extended Abstracts), May 8–13, 2021, Yokohama, Japan. ACM, New York, NY, USA, 9 pages. https://doi.org/10.1145/3411763.3451789
### [5]Maddali, H. T. (2020). Sociality and Skill Sharing in the Garden. Proceedings of the CHI Conference on Human Factors in Computing Systems, 1-17. https://doi.org/10.1145/3313831.3376246
### [6] Google Developers. (2024). Google Maps Platform documentation. Google. https://developers.google.com/maps/documentation
### [7] HTML5 UP. "Free HTML5 Templates." [Online]. Available: https://html5up.net. [Accessed: Sept. 30, 2024].
### [8] Webflow. (n.d.). Webflow: Create a custom website. Retrieved October 14, 2024, from https://webflow.com/


