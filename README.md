# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```
#include <stdio.h>

int main()
{
    int p = 17, a = 2, b = 2;
    int x = 5, y = 1;
    int d = 3;

    int qx = 0, qy = 0;
    int i;

    for(i = 0; i < d; i++)
    {
        if(qx == 0)
        {
            qx = x;
            qy = y;
        }
        else
        {
            int m = ((3 * qx * qx + a) * 9) % p;
            int nx = (m * m - 2 * qx) % p;
            int ny = (m * (qx - nx) - qy) % p;

            qx = (nx + p) % p;
            qy = (ny + p) % p;
        }
    }

    printf("Base Point: (%d, %d)\n", x, y);
    printf("Private Key: %d\n", d);
    printf("Public Key: (%d, %d)\n", qx, qy);

    return 0;
}

```


## Output:
<img width="1541" height="747" alt="image" src="https://github.com/user-attachments/assets/bded7844-0a95-48e2-ac3d-1afdfdeba13f" />


## Result:
The program is executed successfully

