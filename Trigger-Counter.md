# logic circuit

![image](https://github.com/user-attachments/assets/6c323da2-c043-4e7d-b7b7-0d72b4c52f0f)


# ADC

landauでもgaussでも良かったが、結局は特定の範囲を決めるわけではなく、ゆるく下限を決めればよいので、誤差関数`TMath::Erf`で立ち上がりを見てあげて、誤差関数の高さ(`2*par[0]`)の1%の高さになっている部分を数値的に求めてそこを下限に設定

![image](https://github.com/user-attachments/assets/d0e8165c-e7bb-4c41-bed2-7c883ce1aa69)
