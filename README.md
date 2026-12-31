# Remote

ใช้คอมที่บ้านจากมือถือหรือคอมเครื่องอื่น: ดูหน้าจอ, Terminal, ไฟล์, ผู้ช่วย AI, เสียงและอุปกรณ์ และสั่งหลับ/รีสตาร์ต/ปิดคอม ผ่านบัญชี Tailscale ของคุณเอง

> **รุ่นทดลอง:** ยังไม่เคยลองบน iPhone และการปลุกคอมด้วยบอร์ด ESP32 ยังไม่ยืนยันกับคอมจริง แนะนำให้ลองกับเครื่องที่ไม่สำคัญก่อน

## ติดตั้ง

1. โหลด [RemoteInstaller.exe](https://github.com/applandth/remote-app/releases/latest/download/RemoteInstaller.exe) แล้วเปิดบนคอมที่บ้าน
2. ถ้า Windows ขึ้น "Windows protected your PC" แปลว่าโปรแกรมยังไม่มีใบรับรองผู้สร้าง ถ้าโหลดจากหน้านี้ กด **More info** แล้ว **Run anyway**
3. ทำตามทีละขั้น ตัวติดตั้งจะตรวจเครื่อง ลงสิ่งที่ขาด และพาเชื่อมต่อมือถือ

ต้องมี: Windows 10 หรือ 11 แบบ 64 บิต, บัญชีผู้ดูแลระบบ, บัญชี Tailscale และแอป Google Authenticator

- **Android:** ใช้ผ่าน Chrome หรือลง [Remote.apk](https://github.com/applandth/remote-app/releases/latest/download/Remote.apk)
- **iPhone/iPad:** ใช้ผ่าน Safari

## อัปเดต

1. ที่คอมที่บ้าน เปิด **Remote Home** บนเดสก์ท็อป
2. กด **ตรวจและอัปเดต** แล้วทำตามขั้นตอน

อุปกรณ์และค่าที่ตั้งไว้ยังอยู่ แต่ Terminal ที่เปิดค้างใน Remote จะถูกปิด

## เข้าไม่ได้ ทำอย่างไร

ทำที่คอมที่บ้าน เปิด **Remote Home** แล้วดูหัวข้อ **เข้าไม่ได้** ด้านล่าง

- **ลืม PIN:** กดเริ่ม แล้วสแกน QR ด้วยมือถือเพื่อตั้ง PIN ใหม่
- **แอปรหัส 6 หลักหายหรือเปลี่ยนมือถือ:** กดเริ่ม แล้วสแกน QR ใหม่ด้วย Google Authenticator รหัสเก่าจะใช้ไม่ได้ทันที
- **มือถือหาย:** ทำข้อบน แล้วลบเครื่องนั้นใน Remote > ตั้งค่า > อุปกรณ์
- **คอมไม่ตอบเลย:** ดูว่าคอมเปิดอยู่ ไม่ได้หลับ และ Tailscale ที่คอมยังล็อกอินอยู่

ดูว่าแต่ละรุ่นมีอะไรใหม่ได้ที่ [Releases](https://github.com/applandth/remote-app/releases)

## แจ้งปัญหาหรือเสนอความเห็น

เปิดเรื่องใหม่ที่ [Issues](https://github.com/applandth/remote-app/issues/new) บอกเลขรุ่น, รุ่นของ Windows และมือถือ และทำอะไรอยู่ก่อนเกิดปัญหา

หน้านี้เป็นสาธารณะ อย่าใส่รหัส ลิงก์เชิญ หรือข้อมูลส่วนตัว

## English

Use your home PC from your phone or another computer: screen, terminal, files, AI assistant, sound and devices, sleep, restart and shutdown, over your own Tailscale account.

> **Early version:** not tried on an iPhone yet, and waking a real PC with an ESP32 board is not proven. Try it on a PC that is not important first.

**Install**

1. Download [RemoteInstaller.exe](https://github.com/applandth/remote-app/releases/latest/download/RemoteInstaller.exe) and open it on your home PC.
2. Windows may show "Windows protected your PC" because the program has no publisher certificate yet. If you downloaded it from this page, click **More info**, then **Run anyway**.
3. Follow the steps. The installer checks the PC, installs what is missing and helps you connect a phone.

You need 64-bit Windows 10 or 11, an administrator account, a Tailscale account and Google Authenticator.

**Update**

1. On the home PC, open **Remote Home** on the desktop.
2. Click **Check and update** and follow the steps.

Your devices and settings stay. Terminals open in Remote are closed.

**Locked out?**

On the home PC open **Remote Home** and see **Locked out?** at the bottom.

- **Forgot the PIN:** press Start, then scan the QR code with your phone to choose a new one.
- **Lost the 6-digit codes, or a new phone:** press Start, then scan the new QR code with Google Authenticator. The old codes stop at once.
- **Lost a phone:** do the step above, then remove that phone in Remote > Settings > Devices.
- **The PC does not answer:** check that it is on, not asleep, and still signed in to Tailscale.

**Report a problem or give feedback**

Open an [issue](https://github.com/applandth/remote-app/issues/new) with the version, your Windows and phone, and what you did before. The page is public: do not write codes, invite links or private information there.

Licenses of the included programs: [THIRD-PARTY.txt](THIRD-PARTY.txt)
