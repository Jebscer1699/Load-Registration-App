package day19;

import java.util.Scanner;

public class LoadRegistrationApp {

    static Scanner scanner = new Scanner(System.in);
    static double loadBalance = 300.0; // initial balance

    public static void main(String[] args) {

        clearScreen();
        validateUssdCode();

        while (true) {
            try {
                clearScreen();
                mainMenu();
            } catch (Exception e) {
                System.out.println("Invalid Input! Please enter a number.");
                scanner.nextLine(); // clear buffer
            }
        }
    }

    public static void validateUssdCode() {
        System.out.println("Dial *143# to access Globe Services");
        System.out.print("Enter USSD Code: ");

        String ussdCode = scanner.nextLine().trim();

        if (!ussdCode.equals("*143#")) {
            System.out.println("Invalid USSD Code. Exiting...");
            System.exit(0);
        }
    }

    public static void mainMenu() {

        System.out.println("================================");
        System.out.println("      LOAD REGISTRATION");
        System.out.println("================================");
        System.out.println("[1] Go+99");
        System.out.println("[2] Go+149");
        System.out.println("[3] Go+250");
        System.out.println("[4] Check Balance");
        System.out.println("[5] Exit");
        System.out.print("Enter choice: ");

        int mainMenuChoice = scanner.nextInt();

        switch (mainMenuChoice) {

            case 1:
                go99Promo();
                break;

            case 2:
                go149Promo();
                break;

            case 3:
                go250Promo();
                break;

            case 4:
                checkBalance();
                break;

            case 5:
                exitConfirmation();
                break;

            default:
                System.out.println("Invalid Choice!");
        }
    }

    public static void go99Promo() {

        clearScreen();

        System.out.println("*** Go+99 ***");
        System.out.println("8GB Data");
        System.out.println("Unlimited All-Net Texts");
        System.out.println("Valid for 7 Days");

        subscriptionConfirmation("Go+99", 7, 99);
    }

    public static void go149Promo() {

        clearScreen();

        System.out.println("*** Go+149 ***");
        System.out.println("16GB Data");
        System.out.println("Unlimited All-Net Texts");
        System.out.println("Valid for 15 Days");

        subscriptionConfirmation("Go+149", 15, 149);
    }

    public static void go250Promo() {

        clearScreen();

        System.out.println("*** Go+250 ***");
        System.out.println("25GB Data");
        System.out.println("Unlimited All-Net Texts");
        System.out.println("Valid for 15 Days");

        subscriptionConfirmation("Go+250", 15, 250);
    }

    public static void subscriptionConfirmation(String promo, int days, int price) {

        System.out.println("\n[1] Subscribe");
        System.out.println("[2] Back");
        System.out.println("[3] Exit");
        System.out.print("Enter choice: ");

        int confirmationChoice = scanner.nextInt();

        switch (confirmationChoice) {

            case 1:

                if (loadBalance >= price) {

                    loadBalance -= price;

                    System.out.println("\nCongratulations!");
                    System.out.println("You are now subscribed to " + promo);
                    System.out.println("Valid for " + days + " days.");
                    System.out.println("Remaining Balance: P" + loadBalance);

                } else {
                    System.out.println("Insufficient Balance!");
                }

                break;

            case 2:
                return;

            case 3:
                exitConfirmation();
                break;

            default:
                System.out.println("Invalid Choice!");
        }
    }

    public static void checkBalance() {

        System.out.println("\nCurrent Load Balance: P" + loadBalance);
        System.out.println("\nPress Enter to continue...");
        scanner.nextLine();
        scanner.nextLine();
    }

    public static void exitConfirmation() {

        scanner.nextLine();

        System.out.print("\nType Y to exit: ");
        char choice = scanner.nextLine().trim().charAt(0);

        if (choice == 'Y' || choice == 'y') {
            System.out.println("Exiting...");
            System.exit(0);
        }
    }

    public static void clearScreen() {

        System.out.print("\033[H\033[2J");
        System.out.flush();
    }
}
