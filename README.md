
import os
from collections import deque
from highrise import BaseBot, User


class MusicBot(BaseBot):

    def __init__(self):
        super().__init__()
        self.queue = deque()
        self.current_song = None
        self.paused = False

        # ضع معرفات حسابات الإداريين هنا
        self.admins = [
            "YOUR_USER_ID"
        ]

    async def say(self, message):
        await self.highrise.chat(message)

    async def on_chat(self, user: User, message: str):
        message = message.strip()

        if not message.startswith("!"):
            return

        parts = message.split(maxsplit=1)
        command = parts[0].lower()
        argument = parts[1].strip() if len(parts) > 1 else ""

        is_admin = user.id in self.admins

        # المساعدة
        if command == "!help":
            await self.say(
                "🎵 Music Bot Commands:\n"
                "!play اسم الأغنية - طلب أغنية\n"
                "!song - الأغنية الحالية\n"
                "!queue - قائمة الطلبات\n"
                "!request - طريقة الطلب\n"
                "!help - المساعدة\n"
                "!next - تشغيل الطلب التالي (إداري)\n"
                "!skip - تخطي الحالية (إداري)\n"
                "!pause - إيقاف مؤقت (إداري)\n"
                "!resume - استئناف (إداري)\n"
                "!stop - إيقاف (إداري)\n"
                "!clear - مسح الطلبات (إداري)"
            )
            return

        # طلب أغنية
        if command == "!play":
            if not argument:
                await self.say("🎵 اكتب اسم الأغنية بعد !play")
                return

            if len(self.queue) >= 20:
                await self.say("❌ قائمة الأغاني ممتلئة حالياً.")
                return

            self.queue.append({
                "name": argument,
                "user": user.username
            })

            await self.say(
                f"✅ تمت إضافة {argument} إلى قائمة الطلبات!"
            )
            return

        # الأغنية الحالية
        if command in ["!song", "!np"]:
            if self.current_song:
                await self.say(
                    f"🎶 الأغنية الحالية: {self.current_song}"
                )
            else:
                await self.say("لا توجد أغنية محددة حالياً.")
            return

        # قائمة الانتظار
        if command == "!queue":
            if not self.queue:
                await self.say("📭 قائمة الأغاني فارغة.")
                return

            songs = list(self.queue)[:5]
            result = "🎵 قائمة الأغاني:\n"

            for number, song in enumerate(songs, 1):
                result += (
                    f"{number}. {song['name']} "
                    f"— {song['user']}\n"
                )

            await self.say(result)
            return

        # طريقة الطلب
        if command == "!request":
            await self.say(
                "لطلب أغنية اكتب: !play اسم الأغنية 🎵"
            )
            return

        # الأوامر الإدارية
        if command in [
            "!next", "!skip", "!pause",
            "!resume", "!stop", "!clear"
        ]:

            if not is_admin:
                await self.say("⛔ هذا الأمر للإدارة فقط.")
                return

            if command in ["!next", "!skip"]:
                if not self.queue:
                    self.current_song = None
                    await self.say("📭 لا توجد طلبات أخرى.")
                    return

                song = self.queue.popleft()
                self.current_song = song["name"]
                self.paused = False

                await self.say(
                    f"🎶 الطلب التالي: {song['name']} "
                    f"— طلبه {song['user']}"
                )
                return

            if command == "!pause":
                self.paused = True
                await self.say("⏸️ تم وضع حالة البوت على إيقاف مؤقت.")
                return

            if command == "!resume":
                self.paused = False
                await self.say("▶️ تم استئناف حالة البوت.")
                return

            if command == "!stop":
                self.current_song = None
                self.paused = False
                await self.say("⏹️ تم مسح الأغنية الحالية.")
                return

            if command == "!clear":
                self.queue.clear()
                await self.say("🗑️ تم مسح قائمة الطلبات.")
                return

        await self.say("❓ أمر غير معروف. اكتب !help")


