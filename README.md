# -linux-based-python-code
# Linux-Based Python Project
# Temperature Monitoring System
# Finding Maximum and Minimum Temperature

print("====================================")
print("     TEMPERATURE MONITORING SYSTEM")
print("====================================")

# Create an empty list
temperatures = []

# Get number of readings
n = int(input("Enter number of temperature readings: "))

# Check valid number of readings
if n <= 0:
    print("Please enter a positive number.")

else:
    # Collect temperature readings
    for i in range(n):
        print("\nReading", i + 1)
        temp = float(input("Enter temperature in Celsius: "))
        temperatures.append(temp)

    # Calculate maximum and minimum
    maximum = max(temperatures)
    minimum = min(temperatures)

    # Calculate average temperature
    average = sum(temperatures) / n

    # Display results
    print("\n========== RESULTS ==========")

    print("All Temperature Readings:")

    for temp in temperatures:
        print(temp, "°C")

    print("\nMaximum Temperature:", maximum, "°C")
    print("Minimum Temperature:", minimum, "°C")
    print("Average Temperature:", round(average, 2), "°C")

    print("=============================")
    print("Program Executed Successfully")
