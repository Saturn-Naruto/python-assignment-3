import os
import csv
import json

class FileManager:
    def __init__(self, filename):
        self.filename = filename

    def check_file(self):
        if os.path.exists(self.filename):
            print("File found")
            return True
        else:
            print("File not found")
            return False

    def create_output_folder(self, folder="output"):
        if not os.path.exists(folder):
            os.makedirs(folder)

class DataLoader:
    def __init__(self, filename):
        self.filename = filename
        self.students = []

    def load(self):
        try:
            with open(self.filename, encoding="utf-8") as f:
                reader = csv.DictReader(f)
                for row in reader:
                    self.students.append(row)
            print(len(self.students))
        except:
            print("Error")

    def preview(self, n=5):
        for i in range(n):
            s = self.students[i]
            print(s["student_id"], s["age"], s["gender"], s["country"], s["GPA"])

class DataAnalyser:
    def __init__(self, students):
        self.students = students
        self.result = {}

    def analyse(self):
        gpas = []
        high = 0
        for s in self.students:
            try:
                g = float(s["GPA"])
                gpas.append(g)
                if g > 3.5:
                    high += 1
            except:
                continue

        self.result = {
            "total_students": len(self.students),
            "average_gpa": round(sum(gpas) / len(gpas), 2),
            "max_gpa": max(gpas),
            "min_gpa": min(gpas),
            "high_performers": high
        }

        return self.result

    def print_results(self):
        print(self.result)

class ResultSaver:
    def __init__(self, result, path):
        self.result = result
        self.path = path

    def save_json(self):
        try:
            with open(self.path, "w") as f:
                json.dump(self.result, f, indent=4)
            print("Saved")
        except:
            print("Error saving")

fm = FileManager("students.csv")

if not fm.check_file():
    exit()

fm.create_output_folder()

dl = DataLoader("students.csv")
dl.load()
dl.preview()

an = DataAnalyser(dl.students)
an.analyse()
an.print_results()

sv = ResultSaver(an.result, "output/result.json")
sv.save_json()
