документація  збірки апк python 

# 1. Монтуємо диск
from google.colab import drive
drive.mount('/content/drive')

# 2. Встановлюємо залежності
!apt update
!apt install -y libtool autoconf automake pkg-config
!pip install Cython==0.29.36 buildozer

# 3. Створюємо тимчасову локальну папку (НЕ НА ДИСКУ)
!mkdir -p /content/local_build
%cd /content/local_build

# 4. Створюємо простий додаток
with open('main.py', 'w') as f:
    f.write('''
from kivy.app import App
from kivy.uix.label import Label

class TestApp(App):
    def build(self):
        return Label(text='Test')

if __name__ == '__main__':
    TestApp().run()
''')

# 5. Ініціалізуємо та будуємо
!buildozer init
!buildozer android debug

# 6. Копіюємо результат на диск
!cp bin/*.apk /content/drive/MyDrive/ColabProjects/apk_output/

# 7. Показуємо результат
!ls -la /content/drive/MyDrive/ColabProjects/apk_output/
