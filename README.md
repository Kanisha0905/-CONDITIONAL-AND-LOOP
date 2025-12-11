# -CONDITIONAL-AND-LOOP
name=input("Enter Student Name:")
roll=input("Enter Roll number:")
course=input("Enter Course Name:")
print("\n Enter marks out of 100:\n")
s1=int(input("Subject 1:"))
s2=int(input("Subject 2:"))
s3=int(input("Subject 3:"))
s4=int(input("Subject 4:"))
s5=int(input("Subject 5:"))
total=s1+s2+s3+s4+s5
percentage=total/5
if percentage>=90:
    grade="A+"
elif percentage>=80:
    grade="A"
elif percentage>=70:
    grade="B+"
elif percentage>=60:
    grade="B"
elif percentage>=50:
    grade="C"
else:
    grade="Fail"
print("\n=============STUDENT MARKSHEET==========")
print("Name :",name)
print("Roll number:",roll)
print("Course :",course)
print("----------------------")
print("Subject 1 :",s1)
print("Subject 2 :",s2)
print("Subject 3 :",s3)
print("Subject 4 :",s4)
print("Subject 5 :",s5)
print("----------------------")
print("Total Marks:",total)
print("Percentage :",percentage,"%")
print("Grade:",grade)
print("=========================================")


                       

Enter Student Name:Kanisha
Enter Roll number:043
Enter Course Name:computerscience

 Enter marks out of 100:

Subject 1:90
Subject 2:80
Subject 3:85
Subject 4:87
Subject 5:95

=============STUDENT MARKSHEET==========
Name : Kanisha
Roll number: 043
Course : computerscience
----------------------
Subject 1 : 90
Subject 2 : 80
Subject 3 : 85
Subject 4 : 87
Subject 5 : 95
----------------------
Total Marks: 437
Percentage : 87.4 %
Grade: A
=========================================
