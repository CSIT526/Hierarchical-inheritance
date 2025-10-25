# Hierarchical-inheritance
from datetime import date
class person:
    # Initialize the person object with a name,country,and date of birth
    def __init__(self,name,country,date_of_birth):
        self.name = name
        self.country = country
        self.date_of_birth = date_of_birth
        #Calculate the age of the person based on their date of brith
    def calculate_age(self):
        today = date.today()
        age = today.year - self.date_of_birth.year
        if today < date(today.year,self.date_of_birth.month,self.date_of_birth.day):
            age-= 1
        return age

#create three person object with different attributes
person1 = person("sangeetha","ongole", date(2003,8,12))

#Access and print the attribute and calculated age for each person
print("calculated age for each person")
print("*******************************")
print("person 1:")
print("Name:",person1.name)
print("Country :" ,person1.country)
print("Date of brith:",person1.date_of_birth)
print("Age:",person1.calculate_age())
