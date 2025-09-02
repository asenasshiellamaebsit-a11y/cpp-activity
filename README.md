#include <iostream>
using namespace std;

int main() {
    // 1.   
    cout << "Numbers from 0 to 10:" << endl;
    int i = 0;
    while (i <= 10) {
        cout << i << " ";
        i++;
    }
    cout << endl << "Numbers from 10 to 0:" << endl;
    int j = 10;
    while (j >= 0) {
        cout << j << " ";
        j--;
    }
    cout << endl;

 //2.
    int sum = 0, num;
    cout << "Enter positive integers (0 to stop):" << endl;
    while (true) {
        cin >> num;
        if (num == 0) break;
        if (num > 0) sum += num;
    }
    cout << "Sum of positive integers: " << sum << endl;
//3. 
int product = 1, l = 1;
    while ( l <= 5) {
        product *= l;
        l++;
    }
    cout << "Product of numbers from 1 to 5: " << product << endl;

   return 0;
   
}
