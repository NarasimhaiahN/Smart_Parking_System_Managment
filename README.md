# Smart_Parking_System_Managment
#include <stdio.h>
#include <string.h>
/* Each slot's details are stored at the same index in every array */
int slotOccupied[10]; /* 1 = occupied, 0 = free */
char vehicleNo[10][20]; /* vehicle number parked in the slot */
int entryHour[10]; /* hour the vehicle entered (0-23) */
int firstHourRate = 20; /* Rs 20 for the first hour */
int extraHourRate = 10; /* Rs 10 for each extra hour */
int totalSlots = 10;
int totalIncome = 0;
/* Returns the index of the slot where a vehicle is parked, or -1 */
int findVehicle(char number[]) {
 for (int i = 0; i < totalSlots; i++) {
 if (slotOccupied[i] == 1 && strcmp(vehicleNo[i], number) == 0) {
 return i;
 }
 }
 return -1;
}
/* Returns the index of the first free slot, or -1 if the lot is full */
int findFreeSlot(void) {
 for (int i = 0; i < totalSlots; i++) {
 if (slotOccupied[i] == 0) {
 return i;
 }
 }
 return -1;
}
/* Vehicle enters the parking lot */
void enterVehicle(void) {
 char number[20];
 int hour;
 printf("Vehicle number (one word, e.g. KA01AB1234): ");
 scanf("%19s", number);
 if (findVehicle(number) != -1) {
 printf("This vehicle is already parked.\n");
 return;
 }
 int slot = findFreeSlot();
 if (slot == -1) {
 printf("Sorry, the parking lot is full.\n");
 return;
}
 printf("Entry hour (0-23): ");
 scanf("%d", &hour);
 slotOccupied[slot] = 1;
 strcpy(vehicleNo[slot], number);
 entryHour[slot] = hour;
 printf("Vehicle parked in slot %d.\n", slot + 1);
}
/* Vehicle leaves: calculate the bill and free the slot */
void exitVehicle(void) {
 char number[20];
 int hour;
 printf("Vehicle number: ");
 scanf("%19s", number);
 int slot = findVehicle(number);
 if (slot == -1) {
 printf("Vehicle not found in the parking lot.\n");
 return;
 }
 printf("Exit hour (0-23): ");
 scanf("%d", &hour);
 /* Hours parked: at least 1 hour is charged */
 int hoursParked = hour - entryHour[slot];
 if (hoursParked < 0) {
 hoursParked += 24; /* vehicle parked past midnight */
 }
 if (hoursParked == 0) {
 hoursParked = 1;
 }
 int bill;
 if (hoursParked == 1) {
 bill = firstHourRate;
 } else {
 bill = firstHourRate + (hoursParked - 1) * extraHourRate;
 }
 totalIncome += bill;
 printf("Vehicle %s was parked for %d hour(s).\n", number, hoursParked);
 printf("Bill: Rs %d\n", bill);
 slotOccupied[slot] = 0;
 strcpy(vehicleNo[slot], "-");
 entryHour[slot] = 0;
}
/* Show each slot's status */
void showSlots(void) {
 printf("\nSlot Status Vehicle No. Entry Hour\n");
 printf("-----------------------------------------------\n");
for (int i = 0; i < totalSlots; i++) {
 if (slotOccupied[i]) {
 printf("%-6d %-10s %-13s %d\n",
 i + 1, "Occupied", vehicleNo[i], entryHour[i]);
 } else {
 printf("%-6d %-10s %-13s %s\n",
 i + 1, "Free", "-", "-");
 }
 }
}
/* Report: how many slots are used, and the income so far */
void showReport(void) {
 int occupied = 0;
 for (int i = 0; i < totalSlots; i++) {
 if (slotOccupied[i]) {
 occupied++;
 }
 }
 printf("\n===== Parking Report =====\n");
 printf("Total slots: %d\n", totalSlots);
 printf("Occupied: %d\n", occupied);
 printf("Free: %d\n", totalSlots - occupied);
 printf("Total income collected: Rs %d\n", totalIncome);
}
void showMenu(void) {
 printf("\n====== Parking Lot Management ======\n");
 printf("1. Vehicle entry\n");
 printf("2. Vehicle exit and bill\n");
 printf("3. Show slot status\n");
 printf("4. Show report\n");
 printf("5. Exit\n");
 printf("Choose an option: ");
}
int main(void) {
 int choice;
 do {
 showMenu();
 if (scanf("%d", &choice) != 1) {
 printf("Invalid input. Exiting.\n");
 break;
 }
 if (choice == 1) {
 enterVehicle();
 } else if (choice == 2) {
 exitVehicle();
 } else if (choice == 3) {
 showSlots();
 } else if (choice == 4) {
 showReport();
 } else if (choice == 5) {
 printf("Exiting.\n");
} else {
 printf("Invalid option.\n");
 }
 } while (choice != 5);
 return 0;
}