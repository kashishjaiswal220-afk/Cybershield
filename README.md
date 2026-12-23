# CyberShield: Security Dashboard

An educational cybersecurity dashboard built with HTML, CSS and JavaScript. It classifies security events, scores datasets by risk and suggests mitigation steps.

## Features

- **Attack scanner:** flags brute force, phishing, malware and DoS events using keyword rules
- **Dataset analyzer:** scores CSV records as Low, Medium, High or Critical, with charts
- **Mitigation center:** recommended actions for common threats
- **Attack lab summary:** seven web attacks and how to fix them
- **Reports and monitoring:** security summary, attack history and simulated traffic

## Run it

Open `index.html` in any modern browser. No installation is needed.

## Try the dataset analyzer

Go to **Dataset** and click **Use sample data**, or upload a CSV like this:

```csv
event_id,attack_type,failed_logins,requests_per_minute,malware_score,phishing_score,packet_rate,anomaly_score
1,Brute Force,45,600,0.1,0,2000,0.8
2,Normal,1,40,0,0,300,0.05
```

Score columns take values from 0 to 1.

## Limitations

- Detection uses predefined rules and weighted scoring, not a trained machine learning model.
- Network, history and log figures are sample or simulated data.
- This is a learning project, not a tool for protecting real systems.

## Author

Kashish Jaiswal
