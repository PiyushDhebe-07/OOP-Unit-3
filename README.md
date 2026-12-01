C++ Function Overloading Programs

Student Details

Name: Piyush Dhebe

Roll No: AD2340

ZPRN: 125UAD1244

Overview

This repository contains two C++ programs demonstrating compile-time polymorphism through function overloading—a feature in C++ where multiple functions share the same name but differ in the number or data types of their parameters.

Programs Included

1. Function Overloading (01_Function_Overloading.cpp)

Aim: To implement compile-time polymorphism using function overloading.

Description: Demonstrates how a single function name (add) can perform different operations based on argument types and counts:

int add(int, int) — Adds two integers.

double add(double, double) — Adds two floating-point numbers.

int add(int, int, int) — Adds three integers.

string add(string, string) — Concatenates two strings.

2. Area Calculator Using Function Overloading (02_Area_Calculator_Overloading.cpp)

Aim: To calculate areas of different shapes using overloaded functions.

Description: Uses the overloaded calculateArea function to compute the area of four geometric shapes based on the dimensions passed:

Square: int calculateArea(int side)

Rectangle: int calculateArea(int length, int width)

Circle: double calculateArea(double radius)

Triangle: double calculateArea(double base, double height)

How to Compile and Run

Use a C++ compiler such as g++ in your terminal to compile and run each file:

Program 1:

g++ 01_Function_Overloading.cpp -o program1
./program1


Program 2:

g++ 02_Area_Calculator_Overloading.cpp -o program2
./program2
