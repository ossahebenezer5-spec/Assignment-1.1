# Assignment-1.1
C++


#include <iostream>
int main() {
  double Celcius;
  std::cout << "Enter the temperature in Celsius" << std::endl;
  std::cin >> Celcius;

  double Farenheit = (Celcius * 1.8) + 32;

  std::cout << Celcius << "°C is equivalent to" << Farenheit << "°F"
            << std::endl;
  if (Celcius < 0) {
    std::cout << "Freezing!" << std::endl;
  } else if (Celcius > 30) {
    std::cout << "hot!" << std::endl;
  }

  return 0;
}