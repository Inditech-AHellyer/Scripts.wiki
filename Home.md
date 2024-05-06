Welcome to the Scripts wiki!
Uses tiny url

https://tinyurl.com/2s3vvwur

# Set the URL of your script
$url = "https://tinyurl.com/2s3vvwur"

# Download the script
Invoke-WebRequest -Uri $url -OutFile "./autopilot-oobe.ps1"

# Execute the script
./autopilot-oobe.ps1
