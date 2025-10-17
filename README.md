# mening-birinchi-kodim
qisqacha 12ta kombinatsiyali kod holos
[1313.py](https://github.com/user-attachments/files/22975700/1313.py)print("Bizni  qolimizdan nima keladi")

q=("1.Kalkulyator: + | - | * | /")
w=("2.Kabisa yilida tug'ilgaligini aniqlash 1/4")
e=("3.Ovqatlar retseptini bilish")
r=("4.Toq yoki juft sonligini bilish")
print(f"{q}\n{w}\n{e}\n{r}")
a=int(input("Quyidagilardan birini tanlang: "))
if a==1:
    q1=("1.ko'paytirish")
    w2=("2.bo'lish")
    e3=("3.qo'shish")
    r4=("4.ayrish")
    print(f"{q1}\n{w2}\n{e3}\n{r4}")
    a1=int(input("Qaysi amalni bajarmoqchisiz:"))
    if a1==1:
        c=int(input("1chi sonni kiriting :"))
        b=int(input("2chi sonni kiriting :"))
        print(c*b)
    if a1==2:
        q2=int(input("1chi sonni kiriting :"))
        q3=int(input("2chi sonni kiriting :"))
        if q2>q3:
            print(q2/q3)
    if a1==3:
        c1=int(input("1chi sonni kiriting :"))
        c2=int(input("2chi sonni kiriting :"))
        print(c1+c2)
    if a1==4:
        c4=int(input("1chi sonni kiriting :"))
        c5=int(input("2chi sonni kiriting :"))
        if c4>c5:
            print(c4-c5)
        else:
            print("Qaytadan urining!!!")
    print("Bizni tanlaganingiz uchun rahmat!!!")
if a==2:
    we=int(input("Yilingizni kiriting : "))
    if we%4==0:
        print("Siz kabisa yilida tug'ilgan ekansiz!!!")
        print("Bizni tanlaganingiz uchun rahmat!!!")
    elif we%4==1:
        print("Siz 1 yil keyin tug'ilgan ekansiz!")
        print("Bizni tanlaganingiz uchun rahmat!!!")
    else:
        print("Afsuski siz kabisa yilida tug'ilgan emassiz!")
        print("Bizni tanlaganingiz uchun rahmat!!!")
if a==3:#birinchi kun soat12:00 gacha yozildi!!!!!!!!!!!!!!!!
    print("Osh,Mastava,sho'rva,shashlik")
    kl=int(input("Qanday ovqatni tanlamoqchisiz : "))
    nom= ['Osh','Mastava',"sho'rva",'shashlik']
    for zx,xc in enumerate(kl,start=1):
        print(f"{zx}.{xc}")
    if kl==1:
        print("osh uchun mahsulotlar:\nGuruch\nQo'y go'shti\nSabzi\nPiyoz\nO'simlik yog'i\nZira\nSarimsoq piyoz.")
        print("Bizni tanlaganingiz uchun rahmat!!!")
    if kl==2:
        print("Mastava tayyorlash retsepti:\nGuruch\nQo'y go'shti\nSabzi\nKartoshka\nPiyoz\nZiralar kerak bo'ladi.")
        print("Bizni tanlaganingiz uchun rahmat!!!")
    if kl==3:
        print("SHO'rva tayyorlash uchun:\nQo'y go'shti\nKartoshka\nSabzi\nPiyoz\nZiralar kerak bo'ladi.")
        print("Bizni tanlaganingiz uchun rahmat!!!")
    if kl==4:
        print("shashlik tayyorlash uchun:\nMol yoki qo'y go'shti\nPiyoz\nTuz\nMurchlar kerak bo'ladi. ")
        print("Bizni tanlaganingiz uchun rahmat!!!")
    else:
        print("Qaytadan urining!!!")
if a==4:
    mp=int(input("Nechta sonni toq yoki juft ekanini bilmoqchisiz:\n1.\n2.  "))
    if mp==1:
        ghj=("siz bitta sonni kiritishni tanladingiz!\nSonni kiriting: ")
        print(ghj)
        zu=int(input("Sonni kiriting: "))
        if zu%2==0:
            print("Siz kiriitngan son juft ekan!!!")
            print("Bizni tanlaganingiz uchun rahmat!!!")
        elif zu%2!=0:
            print("Siz kiritgan son toq son ekan!")
            print("Bizni tanlaganingiz uchun rahmat!!!")
        else:
            print("Qaytadan urining!!!")
    if mp==2:
        gmj=("siz ikkita sonni kiritishni tanladingiz!\nSonni kiriting: ")
        print(gmj)
        ios=int(input("Birinchi sonni kiriting: "))
        ios1=int(input("Ikkinchi sonni kiriting: "))
        if ios and ios1%2==0:
            print("Siz kiritgan solar {ios},{ios1} ikkisi ham juft son.")
            print("Bizni tanlaganingiz uchun rahmat!!!")
        elif ios and ios1%2==1:
            print("siz kiritgan sonlar {ios},{ios1} toq ekan!")
            print("Bizni tanlaganingiz uchun rahmat!!!")
        elif ios%2==0 and ios1%2==1:
            print("Siz kiritgan son {ios} juft son ekan,{ios1} esa toq son ekan!")
            print("Bizni tanlaganingiz uchun rahmat!!!")
        elif ios%2==1 and ios1%2==0:
            print("Siz kiritgan son {ios} toq son ekan,{ios1} esa juft son ekan!")
            print("Bizni tanlaganingiz uchun rahmat!!!")
        else:
            print("Qaytadan urining !")

        








            






        

    
        
        
    





















