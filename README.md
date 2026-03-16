# IT-tutorial
print("Welcome to the Python Coffee shop")
customer_name = input("What is your name?")
print("hello," + customer_name + "!Let's order some coffee!")

# 定义咖啡价格
coffee_prices = {
    "coffee": 3.50,
    "latte": 4.00,
    "mocha": 4.50
}

# 展示菜单
print("\nMenu:")
for coffee, price in coffee_prices.items():
    print(f"{coffee.capitalize()}: ${price:.2f}")

# 初始化点单记录
orders = {}

while True:
    # 允许用户输入多个咖啡种类（用逗号分隔）
    coffee_input = input("\nWhich coffee(s) would you like to order? (e.g. coffee,latte / type 'done' to finish): ").strip().lower()
    
    if coffee_input == "done":
        print("Order completed!")
        break
    
    # 拆分输入的咖啡种类
    coffee_types = [c.strip() for c in coffee_input.split(",")]
    
    # 验证并处理每个咖啡种类
    valid_coffees = []
    for coffee_type in coffee_types:
        if coffee_type in coffee_prices:
            valid_coffees.append(coffee_type)
        else:
            print(f"Sorry, we don't have '{coffee_type}'. Skipping this one.")
    
    if not valid_coffees:
        continue  # 没有有效咖啡，跳过本次点单
    
    # 逐个询问数量
    for coffee_type in valid_coffees:
        while True:
            try:
                quantity = int(input(f"How many cups of {coffee_type} would you like? "))
                if quantity <= 0:
                    print("Please enter a positive number.")
                    continue
                break
            except ValueError:
                print("Please enter a valid number.")
        
        # 记录订单（累加数量）
        if coffee_type in orders:
            orders[coffee_type] += quantity
        else:
            orders[coffee_type] = quantity

# 计算总金额并展示
if orders:
    total = 0
    print("\n--- Your Order ---")
    for coffee, qty in orders.items():
        subtotal = qty * coffee_prices[coffee]
        total += subtotal
        print(f"{qty} cup(s) of {coffee.capitalize()}: ${subtotal:.2f}")
    print("-------------------")
    print(f"Total: ${total:.2f}")
else:
    print("\nNo orders placed.")
