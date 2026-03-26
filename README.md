# M6-D4
AIM:
write a program to calculate the age of student at the time of admission using nested structure & use structure variable as pointer(use regno,name,birthdate and year admission date as input). For example: Input Result 1 saveetha 12 12 2000 10 10 2021 Approximate Age of Student at the Time of Admission 21 Years
PROGRAM:
```
#include <stdio.h>

// Nested structure for date
struct date {
    int day;
    int month;
    int year;
};

// Main structure
struct student {
    int regno;
    char name[50];
    struct date birth;
    struct date admission;
};

int main() {
    struct student s;
    struct student *ptr = &s;

    // Input
    scanf("%d", &ptr->regno);
    scanf("%s", ptr->name);
    scanf("%d %d %d", &ptr->birth.day, &ptr->birth.month, &ptr->birth.year);
    scanf("%d %d %d", &ptr->admission.day, &ptr->admission.month, &ptr->admission.year);

    // Age calculation
    int age = ptr->admission.year - ptr->birth.year;

    // Adjust if birthday not reached in admission year
    if (ptr->admission.month < ptr->birth.month || 
       (ptr->admission.month == ptr->birth.month && ptr->admission.day < ptr->birth.day)) {
        age--;
    }

    // Output
    printf("Approximate Age of Student at the Time of Admission\n");
    printf("%d Years", age);

    return 0;
}
```
OUTPUT:
<img width="841" height="412" alt="image" src="https://github.com/user-attachments/assets/d0a0792b-ed5b-4c0b-ab97-8e877473f5cb" />
RESULT:
Thus the code run successfully !
