import java.util.*;

// Employee Class
class Employee {
    int id;
    String name;
    double salary;

    public Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    @Override
    public String toString() {
        return "ID: " + id + ", Name: " + name + ", Salary: " + salary;
    }
}

// Main Management System
public class EmployeeManagementSystem {

    static Map<Integer, Employee> empMap = new HashMap<>();
    static Set<Integer> empSet = new HashSet<>();
    static List<Employee> empList = new ArrayList<>();

    static Scanner sc = new Scanner(System.in);

    //  Add Employee
    public static void addEmployee() {
        System.out.print("Enter ID: ");
        int id = sc.nextInt();

        if (empSet.contains(id)) {
            System.out.println("Employee already exists!");
            return;
        }

        sc.nextLine(); // clear buffer
        System.out.print("Enter Name: ");
        String name = sc.nextLine();

        System.out.print("Enter Salary: ");
        double salary = sc.nextDouble();

        Employee emp = new Employee(id, name, salary);

        empMap.put(id, emp);
        empSet.add(id);
        empList.add(emp);

        System.out.println(" Employee added successfully!");
    }

    // Display Employees
    public static void displayEmployees() {
        if (empList.isEmpty()) {
            System.out.println("No employees found.");
            return;
        }

        System.out.println("\n--- Employee List ---");
        for (Employee e : empList) {
            System.out.println(e);
        }
    }

    // Search Employee
    public static void searchEmployee() {
        System.out.print("Enter Employee ID to search: ");
        int id = sc.nextInt();

        if (empMap.containsKey(id)) {
            System.out.println("Found: " + empMap.get(id));
        } else {
            System.out.println("Employee not found!");
        }
    }

    //  Update Employee
    public static void updateEmployee() {
        System.out.print("Enter Employee ID to update: ");
        int id = sc.nextInt();

        if (!empMap.containsKey(id)) {
            System.out.println(" Employee not found!");
            return;
        }

        sc.nextLine(); // clear buffer
        System.out.print("Enter New Name: ");
        String newName = sc.nextLine();

        System.out.print("Enter New Salary: ");
        double newSalary = sc.nextDouble();

        Employee emp = empMap.get(id);
        emp.name = newName;
        emp.salary = newSalary;

        System.out.println(" Employee updated successfully!");
    }

    
    public static void deleteEmployee() {
        System.out.print("Enter Employee ID to delete: ");
        int id = sc.nextInt();

        if (!empMap.containsKey(id)) {
            System.out.println(" Employee not found!");
            return;
        }

        Employee emp = empMap.remove(id);
        empSet.remove(id);
        empList.remove(emp);

        System.out.println("Employee deleted successfully!");
    }

    // Main Menu
    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== Employee Management System =====");
            System.out.println("1. Add Employee");
            System.out.println("2. Display Employees");
            System.out.println("3. Search Employee");
            System.out.println("4. Update Employee");
            System.out.println("5. Delete Employee");
            System.out.println("6. Exit");
            System.out.print("Enter your choice: ");

            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    addEmployee();
                    break;

                case 2:
                    displayEmployees();
                    break;

                case 3:
                    searchEmployee();
                    break;

                case 4:
                    updateEmployee();
                    break;

                case 5:
                    deleteEmployee();
                    break;

                case 6:
                    System.out.println(" Exiting...");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 6);
    }
}
