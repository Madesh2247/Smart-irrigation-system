# 🌱 Smart Irrigation System

<p align="center">

<img src="https://img.shields.io/badge/AI-IoT-success?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python"/>

<img src="https://img.shields.io/badge/Flask-Web%20Application-black?style=for-the-badge&logo=flask"/>

<img src="https://img.shields.io/badge/MySQL-Database-orange?style=for-the-badge&logo=mysql"/>

<img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge"/>

</p>

<h1 align="center">🌾 Smart Irrigation System using AI & IoT</h1>

<p align="center">
An intelligent irrigation solution that combines IoT sensors and weather forecasting to optimize water usage, improve crop health, and reduce water wastage.
</p>

---

# 📖 About the Project

Agriculture consumes a significant portion of the world's freshwater resources. Traditional irrigation methods often result in overwatering or underwatering due to the lack of real-time monitoring.

The **Smart Irrigation System** addresses this challenge by integrating **IoT sensors**, **weather forecasting**, and **automation** to irrigate crops only when required.

The system monitors soil conditions, analyzes environmental data, and helps farmers make informed irrigation decisions while conserving water.

---

# ✨ Features

* 🌱 Soil moisture monitoring
* 🌡 Temperature monitoring
* 💧 Automatic irrigation control
* ☁ Weather forecast integration
* 📊 Real-time monitoring dashboard
* 📱 User-friendly web interface
* 🔔 Smart notifications (if implemented)
* ⚡ Energy-efficient automation
* 🌍 Water conservation
* 📈 Scalable architecture

---

# 🏗 System Architecture

```text
          Weather API
                │
                ▼
        Weather Forecast
                │
                ▼
 Soil Moisture Sensor
 Temperature Sensor
 Humidity Sensor
                │
                ▼
      ESP8266 / Arduino
                │
                ▼
        Flask Web Server
                │
                ▼
         MySQL Database
                │
                ▼
        Web Dashboard
                │
                ▼
         Farmer / User
```

---

# 🔄 System Workflow

```text
Collect Sensor Data
        │
        ▼
Analyze Soil Moisture
        │
        ▼
Fetch Weather Forecast
        │
        ▼
Decision Making
        │
        ▼
Pump ON / Pump OFF
        │
        ▼
Update Dashboard
```

---

# 🛠 Tech Stack

### Programming Languages

* Python
* HTML
* CSS
* JavaScript

### Framework

* Flask

### Database

* MySQL

### Hardware

* ESP8266
* Arduino
* Soil Moisture Sensor
* Temperature Sensor
* Humidity Sensor
* Water Pump Module

### Tools

* VS Code
* Git
* GitHub

---

# 📂 Project Structure

```text
Smart-Irrigation-System
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│
├── database/
│
├── app.py
│
├── requirements.txt
│
└── README.md
```

> Adjust the folder names if they differ from your actual repository.

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/Madesh2247/Smart-irrigation-system.git
```

Go to the project directory

```bash
cd Smart-irrigation-system
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python app.py
```

---

# 💻 Usage

1. Connect the IoT hardware.
2. Start the Flask application.
3. Open the dashboard in your browser.
4. Monitor soil moisture and environmental conditions.
5. Allow the system to automate irrigation based on configured thresholds.

---

# 📷 Screenshots

> Add screenshots here after uploading them.

* 🏠 Home Page
* 📊 Dashboard
* 🌱 Sensor Monitoring
* 💧 Irrigation Control
* 📈 Analytics

---

# 📊 Database

If your project uses MySQL, briefly document your schema here.

Example tables:

* Users
* SensorData
* IrrigationLogs
* WeatherData

Replace these with the actual tables used in your project.

---

# 🌍 Real-World Applications

* Smart Agriculture
* Precision Farming
* Water Conservation
* Greenhouse Monitoring
* Crop Health Management
* Sustainable Farming

---

# 🚀 Future Enhancements

* 🤖 AI-based irrigation prediction
* 📱 Android/iOS application
* ☁ Cloud deployment
* 📡 Live sensor streaming
* 📊 Advanced analytics
* 🌐 Multi-language support
* 🔔 SMS and email alerts
* 🛰 Satellite weather integration

---

# 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a feature branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Madeshwaran**

🎓 B.Tech Artificial Intelligence
🏫 SRM Institute of Science and Technology

📧 Email: **[maddy241306@gmail.com](mailto:maddy241306@gmail.com)**

🌐 Portfolio: **https://madesh2247.github.io/portfolio-website/**

💻 GitHub: **https://github.com/Madesh2247**

---

# ⭐ Support

If you found this project helpful:

* ⭐ Star this repository
* 🍴 Fork it
* 🐞 Report issues
* 💡 Suggest new features

Your support motivates me to build more open-source projects.

---

<p align="center">

Made with ❤️ by **Madeshwaran**

</p>
