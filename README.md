# Electricity-Bill-Calculation-Program-in-C.
#include <stdio.h>

int main() {
    int num, units, i;
    char consumer_id[20], name[30];
    float bill;

    printf("Enter number of consumers: ");
    scanf("%d", &num);

    for (i = 1; i <= num; i++) {
        printf("\n--- Consumer %d ---\n", i);
        printf("Enter Consumer ID: ");
        scanf("%s", consumer_id);
        printf("Enter Consumer Name: ");
        scanf("%s", name);
        printf("Enter Units Consumed: ");
        scanf("%d", &units);

        // Bill calculation 
        if (units <= 100) {
            bill = units * 5;
        }
        else if (units <= 300) {
            bill = (100 * 5) + (units - 100) * 7;
        }
        else {
            bill = (100 * 5) + (200 * 7) + (units - 300) * 10;
        }

        //  result
        printf("\n--- Bill Details ---\n");
        printf("Consumer ID   : %s\n", consumer_id);
        printf("Consumer Name : %s\n", name);
        printf("Units Consumed: %d\n", units);
        printf("Total Bill    : ₹%.2f\n", bill);
    }

    return 0;
}

