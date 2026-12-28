# shomordan.py

my_list = [2, 5, 2, "mmd", "gholam", 5, 2, "mmd", 8, "gholam"]
frequency = {}
for item in my_list:
    if item in frequency:
        frequency[item] += 1
    else:
        frequency[item] = 1
print("فراوانی اعضای لیست:")
print(frequency)
