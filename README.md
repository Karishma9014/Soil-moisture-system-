# Soil-moisture-system-
Soil Moisture Monitoring System checks the amount of moisture present in soil and helps determine when plants need water. The Python program takes soil-moisture readings and automatically decides whether the water pump should be ON or OFF.
# Soil Moisture Monitoring System

print("===== SOIL MOISTURE MONITORING SYSTEM =====")

moisture = float(input("Enter soil moisture (%): "))

print("\nSoil Moisture:", moisture, "%")

if moisture < 40:
    print("Soil Status: DRY")
    print("Water Pump: ON")
    print("Irrigation started.")
elif moisture <= 70:
    print("Soil Status: NORMAL")
    print("Water Pump: OFF")
else:
    print("Soil Status: WET")
    print("Water Pump: OFF")
    print("No irrigation required.")

print("\nMonitoring completed.")
