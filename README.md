# Intelligent-lost-and-found-matchers
An AI-based Python project that intelligently matches lost and found items using item name, color, and location through weighted scoring and search algorithms.

def add_item(items, status):
    name = input("Enter item name: ").strip().lower()
    color = input("Enter color: ").strip().lower()
    location = input("Enter location: ").strip().lower()

    if not name or not color or not location:
        print("Please fill all fields.")
        return

    items.append({
        "status": status,
        "name": name,
        "color": color,
        "location": location
    })

    print("Item added successfully!")


def find_match(items):
    name = input("Enter lost item name: ").strip().lower()
    color = input("Enter color: ").strip().lower()
    location = input("Enter location: ").strip().lower()

    matches = []

    for item in items:
        if item["status"] == "Found":
            score = 0

            if item["name"] == name:
                score += 50

            if item["color"] == color:
                score += 30

            if item["location"] == location:
                score += 20

            if score > 0:
                matches.append((score, item))

    matches.sort(key=lambda x: x[0], reverse=True)

    if not matches:
        print("No matching item found.")
    else:
        for score, item in matches:
            print("\nMatching Item")
            print("Name:", item["name"])
            print("Color:", item["color"])
            print("Location:", item["location"])
            print("Matching Score:", str(score) + "%")


def show_items(items):
    if not items:
        print("No items available.")
        return

    for item in items:
        print(
            item["status"], "|",
            item["name"], "|",
            item["color"], "|",
            item["location"]
        )


def main():
    items = []

    while True:
        print("\n--- Lost and Found Matcher ---")
        print("1. Add Lost Item")
        print("2. Add Found Item")
        print("3. Find Match")
        print("4. Show All Items")
        print("5. Exit")

        choice = input("Enter choice: ")

        if choice == "1":
            add_item(items, "Lost")
        elif choice == "2":
            add_item(items, "Found")
        elif choice == "3":
            find_match(items)
        elif choice == "4":
            show_items(items)
        elif choice == "5":
            print("Program closed.")
            break
        else:
            print("Invalid choice. Try again.")


if __name__ == "__main__":
    main()
