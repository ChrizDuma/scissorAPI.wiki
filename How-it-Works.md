
---
<!-- Table of Contents -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#set-up">Set Up</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
        <li><a href="#codebase-structure">CodeBase Structure</a></li>
        <li><a href="#database">Database</a></li>
        <li><a href="#deployment">Deployment</a></li>
      </ul>
    </li>
    <li>
      <a href="#authentication">Authentication</a>
    </li>
    <li>
      <a href="#link-shorten">Url Shortening</a>
    </li>
    <li>
      <a href="#qr-code">QR-Code Generation</a>
    </li>
    <li>
      <a href="#link-management">Link Management</a>
    </li>   
    <li>
      <a href="#link-redirect">Link Redirection</a>
    </li>
    <li>
      <a href="#extra-feature">Extra Features</a>
      <ul>
        <li><a href="#caching">Caching</a></li>
        <li><a href="#rate-limiting">Rate Limiting</a></li>
      </ul>
    </li>
  </ol>
  <p align="right"><a href="#readme-top">back to top</a></p>
</details>

---
# Set-Up
### Built With:

![Python][python]
![Flask][flask]
![PostgresQL][postgresql]
![SQLite][sqlite]
***

### CodeBase Structure
Scissy is built on a simple codebase structure using the python flask framework. The main components and directories are listed below:
<ul>
 <li><strong>api</strong> : This folder contains the application's logic, models and routes</li>
 <li><strong>images</strong> : The images folder contains all the images displayed in the readMe file and within the wiki</li>
 <li><strong>migrations</strong> : Manages database migrations using the flask-migrate module</li>
 <li><strong>requirements.txt</strong> : Holds all the necessary dependencies required to run this application </li>
 <li><strong>runserver.py</strong> : An application instance that runs the api main file</li>
</ul>


---










[python]: https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54
[flask]: https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white
[sqlite]: https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white
[postgresql]: https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white