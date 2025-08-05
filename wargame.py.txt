import random

class Karakter():
    def __init__(self,name,can):
        self.name = name
        self.can = can

class Ana_Karakter(Karakter):
    def basit_saldiri(self):
        hasar_ana = random.randint(10, 35)
        hasar_düşman = random.randint(5, 20)
        karakter_düşman.can -= hasar_ana

        print(f"Düşmana {hasar_ana}HP hasar verdin")
        print(f"{karakter_düşman.name} sana {hasar_düşman}HP hasar verdi")
        karakter_ana.can -= hasar_düşman


    def şiddetli_saldiri(self):
        hasar_ana = random.randint(60,120)
        hasar_düşman = random.randint(60,120)
        karakter_düşman.can -= hasar_ana
        print(f"Düşmana {hasar_ana}HP hasar verdin")
        print(f"{karakter_düşman.name} sana {hasar_düşman}HP hasar verdi")
        karakter_ana.can -= hasar_düşman


    def ölümcül_saldiri(self):
        hasar_ana = random.randint(150, 200)
        hasar_düşman = 150
        karakter_düşman.can -= hasar_ana
        print(f"Düşmana {hasar_ana}HP hasar verdin")
        print(f"{karakter_düşman.name} sana {hasar_düşman}HP hasar verdi")
        karakter_ana.can -= hasar_düşman


class Düşman_Karakter(Karakter):
    def özel_saldırı(self):
        hasar_düşman = random.randint(200,400)
        karakter_ana.can -= hasar_düşman
        karakter_düşman.can += hasar_düşman * 0.5







def durum_göster():
    print("***** KARŞILAŞMA DURUMU *****")
    print(f"{karakter_ana.name} {karakter_ana.can} HP X {karakter_düşman.can} {karakter_düşman.name}")

karakter_ana = Ana_Karakter("Soldier GX",450)
karakter_düşman = Düşman_Karakter("VioX07",350)


def main():
    hamle1_hak = 300
    hamle2_hak = 20
    hamle3_hak = 1
    while karakter_ana.can > 0 and karakter_düşman.can > 0:
        durum_göster()

        print(f"1.Basit Saldırı/Karşılık OLARAK Düşük BİR SALDIRI ALIRSIN # HAKKIN:{hamle1_hak}")
        print(f"2.ŞİDDETLİ SALDIRI/KARŞILIK OLARAK ORTA BİR SALDIRI ALIRSIN # HAKKIN:{hamle2_hak}")
        print(f"3.ÖLÜMCÜL SALDIRI/KARŞILIK OLARAK CİDDİ BİR SALDIRI ALIRSIN # HAKKIN:{hamle3_hak}")
        hamle = int(input(": "))

        if hamle == 1:
            if hamle1_hak != 0:
                karakter_ana.basit_saldiri()
                hamle1_hak -= 1
            else:
                print(f"1.HAMLENİN SAYISI DOLDU.KULLANAMAZSIN")

        elif hamle == 2:
            if hamle2_hak != 0:
                karakter_ana.şiddetli_saldiri()
                hamle2_hak -= 1
            else:
                print(f"2.HAMLENİN SAYISI DOLDU.KULLANAMAZSIN")

        elif hamle == 3:
            if hamle3_hak !=0:
                karakter_ana.ölümcül_saldiri()
                hamle3_hak -= 1
            else:
                print(f"3.HAMLENİN SAYISI DOLDU KULLANAMAZSIN")

        else:
            print("Geçersiz Hamle")

    print("\n=== Oyun Bitti ===")

    if karakter_ana.can <= 0 and karakter_düşman.can <= 0:
        print("Berabere! İki karakter de öldü.")
    elif karakter_ana.can > 0:
        print(f"{karakter_ana.name} {karakter_ana.can} HP ile KAZANDI!")
    else:
        print(f"{karakter_düşman.name} {karakter_düşman.can} HP ile KAZANDI!")


if __name__ == '__main__':
    main()

