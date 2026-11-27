import java.util.Scanner;

public class CinemaBooking {

    // The cinema seats: 5 rows and 6 seats in each row
    static char[][] seats = new char[5][6];

    // The list of movies
    static String[] movieNames = {"Superman", "Avatar", "Minecraft", "Inside Out", "F1"};

    // Scanner to read what the user types
    static Scanner input = new Scanner(System.in);

    public static void main(String[] args) {
        fillSeats(); // make all seats available ('O') at the start

        int choice;

        do {
            showMenu();
            choice = input.nextInt();

            if (choice == 1) {
                displaySeats();
            } else if (choice == 2) {
                bookSeat();
            } else if (choice == 3) {
                cancelBooking();
            } else if (choice == 4) {
                showMovies();
            } else if (choice == 5) {
                showSeatCount();
            } else if (choice == 0) {
                System.out.println("Thank you for using our cinema. Goodbye!");
            } else {
                System.out.println("Invalid choice. Please try again.");
            }

        } while (choice != 0);
    }

    // Puts 'O' (available) in every seat
    static void fillSeats() {
        for (int i = 0; i < seats.length; i++) {
            for (int j = 0; j < seats[i].length; j++) {
                seats[i][j] = 'O';
            }
        }
    }

    // Prints the main menu
    static void showMenu() {
        System.out.println();
        System.out.println("===== Cinema Menu =====");
        System.out.println("1. Display Seats");
        System.out.println("2. Book Seat");
        System.out.println("3. Cancel Booking");
        System.out.println("4. Show all movies");
        System.out.println("5. Show number of available and booked seats");
        System.out.println("0. Exit");
        System.out.print("Enter your choice: ");
    }

    // Shows all seats as a grid
    static void displaySeats() {
        System.out.println("O = Available, X = Booked");
        System.out.print("       ");
        for (int j = 1; j <= seats[0].length; j++) {
            System.out.print(j + " ");
        }
        System.out.println();

        for (int i = 0; i < seats.length; i++) {
            System.out.print("Row " + (i + 1) + ": ");
            for (int j = 0; j < seats[i].length; j++) {
                System.out.print(seats[i][j] + " ");
            }
            System.out.println();
        }
    }

    // Returns true if the row and seat are inside the cinema
    static boolean isValidSeat(int row, int col) {
        return row >= 1 && row <= seats.length && col >= 1 && col <= seats[0].length;
    }

    // Books a seat
    static void bookSeat() {
        System.out.print("Enter seat number (example: 12 = row 1, seat 2): ");
        int seatNumber = input.nextInt();

        int row = seatNumber / 10; // first digit
        int col = seatNumber % 10; // second digit

        if (!isValidSeat(row, col)) {
            System.out.println("Invalid Seat.");
        } else if (seats[row - 1][col - 1] == 'X') {
            System.out.println("Sorry, this seat is already booked.");
        } else {
            seats[row - 1][col - 1] = 'X';
            System.out.println("Seat booked successfully!");
            checkAlmostFull();
        }
    }

    // Cancels a booked seat
    static void cancelBooking() {
        System.out.print("Enter seat number to cancel (example: 12): ");
        int seatNumber = input.nextInt();

        int row = seatNumber / 10;
        int col = seatNumber % 10;

        if (!isValidSeat(row, col)) {
            System.out.println("Invalid Seat.");
        } else if (seats[row - 1][col - 1] == 'O') {
            System.out.println("This seat is not booked.");
        } else {
            seats[row - 1][col - 1] = 'O';
            System.out.println("Booking cancelled successfully!");
        }
    }

    // Prints all movie names
    static void showMovies() {
        System.out.println("Available movies:");
        for (int i = 0; i < movieNames.length; i++) {
            System.out.println((i + 1) + ". " + movieNames[i]);
        }
    }

    // Counts how many seats are booked
    static int countBooked() {
        int booked = 0;
        for (int i = 0; i < seats.length; i++) {
            for (int j = 0; j < seats[i].length; j++) {
                if (seats[i][j] == 'X') {
                    booked++;
                }
            }
        }
        return booked;
    }

    // Shows the number of available and booked seats
    static void showSeatCount() {
        int total = seats.length * seats[0].length;
        int booked = countBooked();
        int available = total - booked;

        System.out.println("Booked seats: " + booked);
        System.out.println("Available seats: " + available);
        checkAlmostFull();
    }

    // Bonus: prints "Almost Full" when more than 80% of seats are booked
    static void checkAlmostFull() {
        int total = seats.length * seats[0].length;
        double percent = countBooked() * 100.0 / total;

        if (percent > 80) {
            System.out.println("Almost Full");
        }
    }
}
