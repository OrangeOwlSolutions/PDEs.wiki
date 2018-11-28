### Poisson equation:

![](https://latex.codecogs.com/gif.latex?%5Cfrac%7Bd%5E2T%7D%7Bdx%5E2%7D%3D-f%28x%29%20%5C%3B%5C%3B%5C%3B%5C%3B%20x%5Cin%5Ba%2Cb%5D)

![](https://latex.codecogs.com/gif.latex?T%28a%29%20%3D%20T_a)

![](https://latex.codecogs.com/gif.latex?T%28b%29%20%3D%20T_b)

### Discretization points:

![](https://latex.codecogs.com/gif.latex?a%3Dx_1%2C%20x_2%2C%20x_3%2C%20%5Cldots%2C%20x_N%3Db)

### Discretization:

![](https://latex.codecogs.com/gif.latex?T%28x_n%29%20%3D%20T_n)

![](https://latex.codecogs.com/gif.latex?n%3D1%5C%3B%5C%3B%5C%3B%5C%3BT_1%20%3D%20T_a)

![](https://latex.codecogs.com/gif.latex?n%3D2%5C%3B%5C%3B%5C%3B%5C%3B%5Cfrac%7B-T_3&plus;2T_2%7D%7B%5CDelta%20x%5E2%7D%20%3D%20f%28x_2%29&plus;%5Cfrac%7BT_a%7D%7B%5CDelta%20x%5E2%7D)

![](https://latex.codecogs.com/gif.latex?n%3D3%5C%3B%5C%3B%5C%3B%5C%3B%5Cfrac%7B-T_4&plus;2T_3-T_2%7D%7B%5CDelta%20x%5E2%7D%20%3D%20f%28x_3%29)

![](https://latex.codecogs.com/gif.latex?%5Cldots)

![](https://latex.codecogs.com/gif.latex?n%3DN-1%20%5C%3B%5C%3B%5C%3B%5C%3B%20%5Cfrac%7B-T_%7BN-2%7D&plus;2T_%7BN-1%7D%7D%7B%5CDelta%20x%5E2%7D%3Df%28x_%7BN-1%7D%29&plus;%5Cfrac%7BT_b%7D%7B%5CDelta%20x%5E2%7D)

![](https://latex.codecogs.com/gif.latex?n%3DN%5C%3B%5C%3B%5C%3B%5C%3B%20T_N%3DT_b)

The discretized Poisson equation amounts at the solution of the linear system

![](https://latex.codecogs.com/gif.latex?%5Cunderline%7B%5Cunderline%7BA%7D%7D%5C%3B%20%5Cunderline%7By%7D%20%3D%20%5Cunderline%7Bb%7D)

with

![](https://latex.codecogs.com/gif.latex?%5Cunderline%7B%5Cunderline%7BA%7D%7D%3D%5Cbegin%7Bpmatrix%7D%202%26%20-1%26%200%26%200%26%20%5Cldots%26%200%26%200%26%200%5C%5C%20-1%26%202%26%20-1%26%200%26%20%5Cldots%26%200%26%200%26%200%5C%5C%200%26%20-1%26%202%26%20-1%26%20%5Cldots%26%200%26%200%26%200%5C%5C%20%5Cldots%26%20%26%20%26%20%26%20%26%20%26%20%26%20%5C%5C%200%26%200%26%200%26%200%26%20%26%20-1%26%202%26%20-1%5C%5C%200%26%200%26%200%26%200%26%20%5Cldots%26%200%26%20-1%26%202%20%5Cend%7Bpmatrix%7D)

![](https://latex.codecogs.com/gif.latex?%5Cunderline%7By%7D%20%3D%20%5Cbegin%7Bpmatrix%7D%20T_2%5C%5C%20T_3%5C%5C%20T_4%5C%5C%20%5Cldots%5C%5C%20T_%7BN-2%7D%5C%5C%20T_%7BN-1%7D%20%5Cend%7Bpmatrix%7D)

![](https://latex.codecogs.com/gif.latex?%5Cunderline%7Bb%7D%20%3D%20%5Cbegin%7Bpmatrix%7D%20f%28x_2%29&plus;%5Cfrac%7BT_a%7D%7B%5CDelta%20x%5E2%7D%5C%5C%20f%28x_3%29%5C%5C%20f%28x_4%29%5C%5C%20%5Cldots%5C%5C%20f%28x_%7BN-2%7D%29%5C%5C%20f%28x_%7BN-1%7D%29&plus;%5Cfrac%7BT_b%7D%7B%5CDelta%20x%5E2%7D%20%5Cend%7Bpmatrix%7D)

Although the system matrix is tridiagonal, in the Matlab code the solution of the linear system is obtained without exploiting this information.