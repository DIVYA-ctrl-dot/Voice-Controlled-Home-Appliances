# Voice-Controlled-Home-Appliances
Use Google Assistant / Alexa to control appliances.
#define BLYNK_TEMPLATE_ID   "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "Voice_Control_Home"
#define BLYNK_AUTH_TOKEN    "YOUR_BLYNK_AUTH_TOKEN"

#include <WiFi.h>
#include <WiFiClient.h>
#include <BlynkSimpleEsp32.h>

// Your WiFi credentials
char ssid[] = "YOUR_WIFI_NAME";
char pass[] = "YOUR_WIFI_PASSWORD";

// Blynk Authentication Token (from Blynk app)
char auth[] = BLYNK_AUTH_TOKEN;

// Assign relay pins
int relay1 = 26;   // Appliance 1 (Light)
int relay2 = 27;   // Appliance 2 (Fan)

void setup() {
  Serial.begin(115200);

  // Initialize Relays
  pinMode(relay1, OUTPUT);
  pinMode(relay2, OUTPUT);
  digitalWrite(relay1, HIGH);  // OFF state
  digitalWrite(relay2, HIGH);

  // Connect to WiFi + Blynk
  Blynk.begin(auth, ssid, pass);
  Serial.println("Voice Controlled Home Appliances Ready!");
}

// Blynk Virtual Pins
BLYNK_WRITE(V1) {
  int value = param.asInt(); // Get value from Google Assistant/IFTTT
  digitalWrite(relay1, value ? LOW : HIGH);  // LOW = ON
}

BLYNK_WRITE(V2) {
  int value = param.asInt();
  digitalWrite(relay2, value ? LOW : HIGH);
}

void loop() {
  Blynk.run();
}
