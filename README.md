<div align="center" style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; line-height:1.6;">

  <h1 style="margin-bottom:5px;">🏠 Smart Home Automation using ESP32 & Voice Assistants</h1>
  <p style="max-width:900px; color:#555;">
    An end-to-end IoT-based home automation system using <b>ESP32</b> and
    <b>ESP RainMaker</b>, enabling secure and reliable control of household
    appliances through <b>Google Assistant</b>, <b>Amazon Alexa</b>,
    and manual interfaces.
  </p>

  <hr style="width:90%; margin:25px 0;" />

</div>

<h2>📌 Project Overview</h2>
<p>
This project implements a <b>real-world smart home automation system</b> focused on
safety, reliability, and scalability rather than demo-level automation.
The system allows users to control appliances via voice commands, mobile app,
and physical switches while maintaining fail-safe behavior.
</p>

<h2>🧠 System Architecture</h2>

<pre style="background:#f6f8fa; padding:15px; border-radius:6px; overflow:auto;">
Voice Assistant (Google / Alexa)
            ↓
       ESP RainMaker Cloud
            ↓
        ESP32 DevKit V1
            ↓
   Solid State Relay (SSR)
            ↓
      230V AC Appliances
</pre>

<ul>
  <li>Cloud-based orchestration using ESP RainMaker</li>
  <li>Native voice integration (no third-party services like IFTTT)</li>
  <li>Manual override for reliability</li>
  <li>Fail-safe appliance behavior</li>
</ul>

<h2>🛠 Hardware Specifications</h2>

<table border="1" cellpadding="10" cellspacing="0" style="border-collapse:collapse; width:100%; max-width:800px;">
  <tr style="background:#f0f0f0;">
    <th align="left">Component</th>
    <th align="left">Details</th>
  </tr>
  <tr>
    <td>Microcontroller</td>
    <td>ESP32 DevKit V1</td>
  </tr>
  <tr>
    <td>Relay Type</td>
    <td>Solid State Relay (SSR)</td>
  </tr>
  <tr>
    <td>Load Voltage</td>
    <td>230V AC</td>
  </tr>
  <tr>
    <td>Number of Loads</td>
    <td>4 Appliances</td>
  </tr>
  <tr>
    <td>Manual Control</td>
    <td>Physical switches + RainMaker app</td>
  </tr>
</table>

<h2>🎙 Voice Assistant Integration</h2>
<ul>
  <li>Google Assistant – Tested</li>
  <li>Amazon Alexa – Tested</li>
  <li>Native ESP RainMaker voice support</li>
</ul>

<p>
Using native RainMaker integration ensures secure authentication,
low latency, and long-term maintainability.
</p>

<h2>🔐 Security & Reliability</h2>
<ul>
  <li>Device authentication via ESP RainMaker</li>
  <li>Secure cloud-to-device communication</li>
  <li><b>Fail-safe logic:</b> appliances remain OFF during controller failures</li>
  <li>Manual control works independently of cloud state</li>
</ul>

<h2>📂 Repository Structure</h2>

<pre style="background:#f6f8fa; padding:15px; border-radius:6px;">
smart-home-automation-voice-assistants/
│
├── firmware/        
├── hardware/        
├── docs/            
├── media/           
├── README.md
└── LICENSE
</pre>

<h2>🧪 Implementation Highlights</h2>
<ul>
  <li>End-to-end IoT system design</li>
  <li>Multi-modal control (voice, app, manual)</li>
  <li>Electrical safety with SSR and fail-off logic</li>
  <li>Designed for real residential voltage levels</li>
</ul>

<h2>🏆 Recognition & Validation</h2>
<ul>
  <li>Presented at national-level technical competitions</li>
  <li>Technical paper accepted in conference proceedings</li>
  <li>Evaluated by academic and industry reviewers</li>
</ul>

<p><i>Demo video and photographs will be added.</i></p>

<h2>📈 Use Cases</h2>
<ul>
  <li>Smart residential automation</li>
  <li>Assistive living environments</li>
  <li>Academic-to-industry IoT demonstrations</li>
  <li>Voice-driven appliance control systems</li>
</ul>

<h2>🚀 Future Enhancements</h2>
<ul>
  <li>Energy consumption monitoring</li>
  <li>Role-based access control</li>
  <li>Local network fallback control</li>
  <li>Integration with environmental sensors</li>
</ul>

<hr />
<h2>🤝 Contributors</h2>

<ul>
  <li><b>Ketki Rahegaonkar</li>
  <li><b>Shubhangi Bhale</li>
  <li><b>Ritesh Falfale</li>
</ul>

<p style="color:#555;">
This project was developed through collaborative effort, with clear ownership
and responsibility across hardware, firmware, and system validation.
</p>

<hr/>

<h2 align="center">👤 Author</h2>

<h3 align="center">Ayush Padmawar</h3>


<p align="center">
  <em>
    Built with a focus on engineering fundamentals, electrical safety,
    and real-world deployment readiness.
  </em>
</p>
