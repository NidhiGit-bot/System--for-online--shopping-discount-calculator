# System--for-online--shopping-discount-calculator
Basic c-program for online shopping discount calculator
#include <stdio.h>

int main() {
float purchase_amount,discount,final_amount;

printf("Enter purchase_amount:");
scanf("%f",&purchase_amount);


if(purchase_amount<1000){
discount=0;
}
else if(purchase_amount>=1000&&purchase_amount<1500){
discount=50;
}
else if(purchase_amount>=1500&&purchase_amount<2000){
    discount=200;
}
else if(purchase_amount>=2000&&purchase_amount<3500){
    discount=350;
}
else{ 
    discount=500;
}
final_amount=purchase_amount-discount;
printf("Discount:%f\n",discount);

printf("Final Amount:%f\n",final_amount);



    return 0;
}

