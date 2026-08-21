#include <stdio.h>

int main() {
    int choice;
    int light = 0, fan = 0, tv = 0;

    while (1) {
        printf("\n===== HOME AUTOMATION SYSTEM =====\n");
        printf("1. Turn ON/OFF Light\n");
        printf("2. Turn ON/OFF Fan\n");
        printf("3. Turn ON/OFF TV\n");
        printf("4. Display Device Status\n");
        printf("5. Exit\n");

        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                light = !light;
                printf("Light is now %s.\n", light ? "ON" : "OFF");
                break;

            case 2:
                fan = !fan;
                printf("Fan is now %s.\n", fan ? "ON" : "OFF");
                break;

            case 3:
                tv = !tv;
                printf("TV is now %s.\n", tv ? "ON" : "OFF");
                break;

            case 4:
                printf("\n----- DEVICE STATUS -----\n");
                printf("Light : %s\n", light ? "ON" : "OFF");
                printf("Fan   : %s\n", fan ? "ON" : "OFF");
                printf("TV    : %s\n", tv ? "ON" : "OFF");
                break;

            case 5:
                printf("\nExiting Home Automation System...\n");
                return 0;

            default:
                printf("\nInvalid choice! Please try again.\n");
        }
    }

    return 0;
}
