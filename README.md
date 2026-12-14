# funciones-y-procedimientos- #include <iostream>
#include <iomanip>
using namespace std;

// Calcula el total de la venta (cantidad x precio).
// Si el total supera 5,000 se aplica un 10 % de descuento.
double calcularTotalPagar(int cantidad, double precio) {
    double total = cantidad * precio;

    if (total > 5000) {
        total = total * 0.90;   // 10 % menos
    }

    return total;
}

// Procedimiento: solo muestra el total en pantalla, no devuelve nada.
void mostrarTotal(double totalPagar) {
    cout << fixed << setprecision(2);
    cout << "Total a pagar: " << totalPagar << endl;
}

int main() {
    int cantidad;
    double precio;

    cout << "Cantidad: ";
    cin >> cantidad;
    cout << "Precio: ";
    cin >> precio;

    if (cantidad <= 0 || precio <= 0) {
        cout << "Error: la cantidad y el precio deben ser mayores que 0." << endl;
        return 1;
    }

    double totalPagar = calcularTotalPagar(cantidad, precio);
    mostrarTotal(totalPagar);

    return 0;
}
