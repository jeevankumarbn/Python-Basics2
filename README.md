data = {
    "A": [10, 20],
    "B": [30, 40]
}

x = data["A"]

x.append(50)

print(data)

# {'A': [10, 20, 50], 'B': [30, 40]}

text = "Python"

print(text[::-1])       #"nohtyP"
print(text[-4:-1])      #"tho"


students = {
    "Jeevan": {
        "marks": [80, 90]
    }
}

students["Jeevan"]["marks"].append(100)

print(sum(students["Jeevan"]["marks"]))  #170 + 100 = 270

