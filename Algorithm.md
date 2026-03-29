# 🔁 Algorithm – FlowSureX (Saline Flow Surveillance System)

## Step-by-Step Algorithm

1. **Start the system**

2. **Initialize components**

   * Arduino UNO
   * IR Slot Sensor
   * LED
   * Buzzer
   * LCD Display

3. **Begin continuous monitoring**

4. **Read IR sensor input**

   * Detect saline drops passing through the drip chamber

5. **Analyze flow condition**

   * If drops are detected at normal intervals → Flow is NORMAL
   * If drops are too slow → Flow is SLOW
   * If drops are too fast → Flow is FAST
   * If no drops are detected → Flow is STOPPED / EMPTY

6. **Trigger alert condition**

   * If flow is abnormal (slow/fast/none):

     * Turn ON LED
     * Activate buzzer
     * Display alert message on LCD

7. **Display status**

   * Show real-time flow status on LCD:

     * “Normal Flow”
     * “No Flow Detected”
     * “Flow Irregular”

8. **Wait for nurse intervention**

   * Nurse checks and corrects the issue
   * System can be reset if required

9. **Repeat process continuously**

10. **End (runs indefinitely in loop)**

---

## 🔍 Logic

* Input: IR sensor (drop detection)
* Processing: Arduino (flow analysis)
* Output: LED + Buzzer + LCD alerts

---

## ⚠️ Conditions Used

* Drop interval threshold → Determines flow type
* Timeout condition → Detects no flow

---

## 📌 Note

This algorithm is implemented using embedded C in Arduino IDE and runs continuously to ensure real-time monitoring and alert generation.
