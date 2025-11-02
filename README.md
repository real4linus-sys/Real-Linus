# Real-Linus
MyTech Hub update for programming OOP

# 1. Abstraction
# An abstract base class (ABC) defining a common interface for all vehicles.
# It requires subclasses to implement the 'start_engine' method.
class Vehicle(ABC):
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

    @abstractmethod
    def start_engine(self):
        pass

    def display_info(self):
        """A concrete method in the abstract class."""
        print(f"Vehicle: {self.brand} {self.model}")

# 2. Encapsulation and Inheritance
# The Car class inherits from Vehicle.
# It encapsulates data using a private-like attribute (convention using __).
class Car(Vehicle):
    def __init__(self, brand, model, __fuel_level):
        super().__init__(brand, model) # Initialize parent class attributes
        self.__fuel_level = __fuel_level # Encapsulated private-like attribute

    # Public method to access the encapsulated fuel level (getter)
    def get_fuel_level(self):
        return self.__fuel_level

    # Public method to modify the encapsulated fuel level (setter with validation)
    def refuel(self, amount):
        if amount > 0:
            self.__fuel_level += amount
            print(f"Refueled {amount} units. New fuel level: {self.__fuel_level}")
        else:
            print("Amount must be positive.")

    # Implementation of the abstract method from the parent class (Polymorphism)
    def start_engine(self):
        if self.__fuel_level > 0:
            return "Car engine started with a vroom!"
        else:
            return "Cannot start engine, fuel level is empty."

# 3. Polymorphism
# Another class inheriting from Vehicle with its own start_engine implementation.
class ElectricCar(Vehicle):
    def __init__(self, brand, model, __battery_charge):
        super().__init__(brand, model)
        self.__battery_charge = __battery_charge

    # Implementation of the abstract method (Polymorphism)
    def start_engine(self):
        if self.__battery_charge > 10:
            return "Electric car is silently powered on."
        else:
            return "Battery too low to start."

    def charge(self, amount):
        # Additional method specific to ElectricCar
        self.__battery_charge += amount
        print(f"Charged {amount}%. New charge level: {self.__battery_charge}%")

# Main part of the program demonstrating all principles
if __name__ == "__main__":
    # Create objects of different classes
    my_car = Car("Toyota", "Corolla", 50)
    my_electric_car = ElectricCar("Tesla", "Model 3", 85)

    # Demonstrate Abstraction and Polymorphism:
    # A common function can work with both car types because they share a common
    # interface (the 'Vehicle' abstract base class with a 'start_engine' method).
    vehicles = [my_car, my_electric_car]

    print("--- Demonstrating Abstraction and Polymorphism ---")
    for vehicle in vehicles:
        vehicle.display_info() # Uses inherited method
        # Calls the appropriate start_engine based on the object's type (Polymorphism)
        print(vehicle.start_engine())
        print("-" * 20)

    # Demonstrate Encapsulation:
    print("\n--- Demonstrating Encapsulation ---")
    print(f"Current fuel level of the Toyota: {my_car.get_fuel_level()}")
    my_car.refuel(10)
    my_car.refuel(-5) # Shows validation in setter
    # The following line would cause an error or an unintended behavior in a strict OOP language,
    # but in Python, it's a convention not to access directly:
    # print(my_car.__fuel_level)
