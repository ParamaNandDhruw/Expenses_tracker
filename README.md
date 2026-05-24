import json
import math
import os
import datetime

F = "expenses.json"
  
if not os.path.exists(F):
        with open(F, "w")as f:
            json.dump([], f)
        
    
    
def load_expenses():
    with open(F, "r") as f:
        return json.load(f)
        
def save_expenses(data):
            with open(F, "w") as f:
                json.dump(data, f, indent=4)             

def add_expense():
        print("1. Food")
        print("2. Travel")
        print("3. daily Expenses")
        
        
        choice = input("Enter option: ")
        name = input("name: ")
        amound = input("Amound: ")
        
        
        if choice == "1":
            expense =  {
                          "option": "Food"
                          ,"name": name,
                           "amound": amound,
                           "date": str(datetime.date.today())
            } 
            
        elif choice == "2":
            expense = {
                         "option": "Travel",
                         "name": name,
                         "amound": amound,
                         "date": str(datetime.date.today())
            }
           
        elif choice == "3":
            expense = {
                        "option": "daily_needs",
                        "name": name, 
                        "amound": amound,
                        "date": str(datetime.date.today())
            }
             
        else:
             print("Exiting....")  
             return
        
        data = load_expenses()
        data.append(expense)          
        save_expenses(data) 
        
def monthly_report():
        data = load_expenses()
        
        currect_date = datetime.date.today().month
        years = datetime.date.today().year
        
        total = 0
        
        for expenses in data:
                
                expense_data = datetime.datetime.strptime(expenses["date"],"%y, %m, %d")
                
                if expense_data.month == currect_date and years.year == currect_date.year:             
                       print(f"{expenses["option"]} | {expenses["name"]} | {expenses["amound"]}")
                       total += float(expenses["amoud"])     
        print(f"\nTotal Expense:  ${total}")     

def show_expenses():
    data = load_expenses()
    print(data)                 
while True:
            print("------ Expenses Tracker -------")
            print("\n1. add Expenses")
            print("2. monthly Report ")
            print("3. Exit")
            user_choice = input("Enter option ")
            
            if user_choice == "1":
                add_expense()
                
            elif user_choice == "2":
                 monthly_report()
            
            elif user_choice == "3":
                show_expenses()          
            else:
                print("Exiting.....")
                break
            
            
                                                             
                                                                                                                          
                          
                                                                             
                                                                             # Expenses_tracker