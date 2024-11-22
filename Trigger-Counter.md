# logic circuit

![image](https://github.com/user-attachments/assets/29e68c6d-ce11-4912-9fe7-1bc24e324223)


# ADC

landauでもgaussでも良かったが、結局は特定の範囲を決めるわけではなく、ゆるく下限を決めればよいので、誤差関数`TMath::Erf`で立ち上がりを見てあげて、誤差関数の高さ(`2*par[0]`)の1%の高さになっている部分を数値的に求めてそこを下限に設定

![image](https://github.com/user-attachments/assets/d0e8165c-e7bb-4c41-bed2-7c883ce1aa69)
