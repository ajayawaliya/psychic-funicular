# psychic-funicular
import java.util.Random;
import java.util.Scanner;

public class FightingGame {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Random random = new Random();

        int playerHealth = 100;
        int enemyHealth = 100;

        System.out.println("🥊 WELCOME TO THE FIGHTING GAME 🥊");
        System.out.println("You vs Enemy!");
        System.out.println("--------------------------------");

        while (playerHealth > 0 && enemyHealth > 0) {

            // Show health
            System.out.println("\nYour Health: " + playerHealth);
            System.out.println("Enemy Health: " + enemyHealth);

            // Player turn
            System.out.println("\nChoose your attack:");
            System.out.println("1. Punch (10 damage)");
            System.out.println("2. Kick (15 damage)");
            System.out.println("3. Special Attack (25 damage, risky)");
            System.out.print("Enter choice: ");

            int choice = scanner.nextInt();
            int playerDamage = 0;

            switch (choice) {
                case 1:
                    playerDamage = 10;
                    break;
                case 2:
                    playerDamage = 15;
                    break;
                case 3:
                    if (random.nextBoolean()) {
                        playerDamage = 25;
                        System.out.println("🔥 Special attack HIT!");
                    } else {
                        playerDamage = 0;
                        System.out.println("❌ Special attack MISSED!");
                    }
                    break;
                default:
                    System.out.println("Invalid move! You missed your turn.");
            }

            enemyHealth -= playerDamage;
            if (enemyHealth <= 0) {
                break;
            }

            // Enemy turn
            int enemyDamage = random.nextInt(15) + 5; // 5–19 damage
            System.out.println("Enemy attacks and deals " + enemyDamage + " damage!");
            playerHealth -= enemyDamage;
        }

        // Game result
        if (playerHealth > 0) {
            System.out.println("\n🏆 YOU WIN! Enemy defeated!");
        } else {
            System.out.println("\n💀 YOU LOSE! Enemy wins!");
        }

        scanner.close();
    }
}
