import telebot
import random
import datetime
from telebot import types

TOKEN = "YOUR_BOT_TOKEN"
bot = telebot.TeleBot(8257358377:AAEVFNNpFsX6IIwvAVw2lxtDs_2jTt4WYPM)

# Foydalanuvchi ma'lumotlari (realda bu bazada bo‘ladi)
user_data = {}  # {user_id: {'balance': 20, 'referrals': 0, 'total_subs': 0, 'active_subs': 0, 'last_bonus': "2025-08-06", 'language': 'uz'}}
ADMIN_USERNAME = "@LAPASOV21"

# Buyurtmalar va obuna logikasi
orders = []
order_counter = 100000

# --- Asosiy menyu ---
def main_menu_markup():
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("Hisobim", "O'yinlar", "Obuna bo'lish", "Kunlik bonus")
    markup.add("Buyurtma")
    return markup

# --- Start va menyu ---
@bot.message_handler(commands=['start'])
def start(message):
    user_id = message.from_user.id
    if user_id not in user_data:
        user_data[user_id] = {'balance': 20, 'referrals': 0, 'total_subs': 0, 'active_subs': 0, 'last_bonus': "", 'language': "uz"}
    bot.send_message(message.chat.id, "👋 Botga xush kelibsiz! Asosiy menyu:", reply_markup=main_menu_markup())

# --- Hisobim ---
@bot.message_handler(func=lambda m: m.text == "Hisobim")
def show_account_menu(message):
    user_id = message.from_user.id
    data = user_data.get(user_id, {'balance': 0, 'referrals': 0, 'total_subs': 0, 'active_subs': 0})
    text = (
        f"🇺🇿 Hisobingiz: {data['balance']} tanga\n"
        f"👣 Do‘stlaringiz: {data['referrals']} dona\n"
        f"📛 Umumiy obuna: {data['total_subs']} dona\n"
        f"🔔 Faol obuna: {data['active_subs']} dona\n"
        f"🆔 Id raqamingiz: {user_id}"
    )
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("🏦 Hisob to'ldirish")
    markup.add("🇺🇿 Tilni almashtirish")
    markup.add("♻️ Mablag' ko'chirish")
    markup.add("🔙 Menyu")
    bot.send_message(message.chat.id, text, reply_markup=markup)

@bot.message_handler(func=lambda m: m.text == "🏦 Hisob to'ldirish")
def top_up_balance(message):
    bot.send_message(message.chat.id, f"Hisobingizni to'ldirish uchun {ADMIN_USERNAME} ga murojaat qiling!")

# --- Tilni almashtirish ---
@bot.message_handler(func=lambda m: m.text == "🇺🇿 Tilni almashtirish")
def change_language(message):
    text = "Tilni tanlang:"
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.row("🇺🇿 O'zbek tili", "🇷🇺 Русский язык", "🇺🇸 English")
    markup.add("🔙 Menyu")
    bot.send_message(message.chat.id, text, reply_markup=markup)

@bot.message_handler(func=lambda m: m.text in ["🇺🇿 O'zbek tili", "🇷🇺 Русский язык", "🇺🇸 English"])
def after_language_choose(message):
    user_id = message.from_user.id
    lang_map = {
        "🇺🇿 O'zbek tili": "uz",
        "🇷🇺 Русский язык": "ru",
        "🇺🇸 English": "en"
    }
    user_data[user_id]["language"] = lang_map[message.text]
    bot.send_message(message.chat.id, "Til muvaffaqiyatli o'zgartirildi!", reply_markup=main_menu_markup())

# --- Mablag' ko'chirish ---
@bot.message_handler(func=lambda m: m.text == "♻️ Mablag' ko'chirish")
def transfer_funds(message):
    msg = bot.send_message(message.chat.id, "Qaysi foydalanuvchiga tanga ko'chirmoqchisiz? (Id raqamini kiriting):")
    bot.register_next_step_handler(msg, process_transfer_id)

def process_transfer_id(message):
    try:
        to_user_id = int(message.text)
        if to_user_id == message.from_user.id:
            bot.send_message(message.chat.id, "O'zingizga mablag' ko'chira olmaysiz!")
            return
        msg = bot.send_message(message.chat.id, "Qancha tanga yubormoqchisiz?")
        bot.register_next_step_handler(msg, lambda m: process_transfer_amount(m, to_user_id))
    except ValueError:
        bot.send_message(message.chat.id, "Noto'g'ri ID raqam. Qayta urinib ko'ring.")

def process_transfer_amount(message, to_user_id):
    try:
        amount = int(message.text)
        from_user_id = message.from_user.id
        if user_data[from_user_id]['balance'] < amount:
            bot.send_message(message.chat.id, "Sizda yetarli tanga yo'q!")
            return
        if amount <= 0:
            bot.send_message(message.chat.id, "Miqdor musbat bo'lishi kerak!")
            return
        user_data[from_user_id]['balance'] -= amount
        user_data.setdefault(to_user_id, {"balance": 20, "referrals": 0, "total_subs": 0, "active_subs": 0, "last_bonus": "", "language": "uz"})
        user_data[to_user_id]['balance'] += amount
        bot.send_message(message.chat.id, f"{amount} tanga muvaffaqiyatli ko'chirildi! ✅")
        bot.send_message(to_user_id, f"Sizga {amount} tanga boshqa foydalanuvchidan o'tkazildi! ✅")
    except ValueError:
        bot.send_message(message.chat.id, "Noto'g'ri miqdor.")

@bot.message_handler(func=lambda m: m.text == "🔙 Menyu")
def back_to_menu(message):
    bot.send_message(message.chat.id, "🏠 Asosiy menyu", reply_markup=main_menu_markup())

# --- O'yinlar ---
def get_bet_keyboard():
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True, row_width=5)
    btns = ["5T", "10T", "15T", "25T", "40T", "50T", "65T", "80T", "100T", "500T", "1000T", "5000T", "10000T"]
    markup.add(*btns)
    markup.add("🔙 Menyu")
    return markup

@bot.message_handler(func=lambda m: m.text == "O'yinlar")
def games_menu(message):
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("🎰 Ruletka", "⚽ Futbol", "🏀 Basketbol")
    markup.add("🔙 Menyu")
    bot.send_message(message.chat.id, "O'yin turini tanlang:", reply_markup=markup)

@bot.message_handler(func=lambda m: m.text in ["🎰 Ruletka", "⚽ Futbol", "🏀 Basketbol"])
def game_intro(message):
    game_type = message.text
    text = f"{game_type} o'yiniga xush kelibsiz!\nMinimal tikish: 5 tanga, maksimal: 10 000 tanga.\nTikish miqdorini tanlang:"
    bot.send_message(message.chat.id, text, reply_markup=get_bet_keyboard())

@bot.message_handler(func=lambda m: m.text.endswith("T") and m.text[:-1].isdigit())
def game_play(message):
    user_id = message.from_user.id
    amount = int(message.text[:-1])
    if user_id not in user_data:
        user_data[user_id] = {'balance': 20, 'referrals': 0, 'total_subs': 0, 'active_subs': 0, 'last_bonus': "", 'language': "uz"}
    if amount < 5:
        bot.send_message(message.chat.id, "O'yinda qatnashish uchun kamida 5 tanga tikish kerak!")
        return
    if amount > 10000:
        bot.send_message(message.chat.id, "Bir o'yinda maksimal tikish 10 000 tanga!")
        return
    if user_data[user_id]['balance'] < amount:
        bot.send_message(message.chat.id, f"Hisobingizda yetarli tanga yo'q! Balans: {user_data[user_id]['balance']} tanga")
        return

    user_data[user_id]['balance'] -= amount
    # O'yin turiga qarab natija
    if message.reply_to_message and message.reply_to_message.text:
        game_type = message.reply_to_message.text
    else:
        game_type = "O'yin"
    if "Ruletka" in game_type or "🎰" in game_type:
        symbols = ["🍎", "🍊", "🍋", "🍇", "🍓", "7️⃣"]
        result = [random.choice(symbols) for _ in range(3)]
        if result == ["7️⃣", "7️⃣", "7️⃣"]:
            win = amount * 10
            user_data[user_id]['balance'] += win
            msg = f"🎰 {' '.join(result)}\n\n🎉 JACKPOT! Siz {win} tanga yutdingiz!"
        elif result[0] == result[1] == result[2]:
            win = amount * 3
            user_data[user_id]['balance'] += win
            msg = f"🎰 {' '.join(result)}\n\n🎉 Siz {win} tanga yutdingiz!"
        else:
            msg = f"🎰 {' '.join(result)}\n\n😔 Yutqazdingiz! {amount} tanga yo'qoldi."
        bot.send_message(message.chat.id, msg)
    elif "Futbol" in game_type or "⚽" in game_type:
        win = random.choice([True, False])
        if win:
            prize = amount * 2
            user_data[user_id]['balance'] += prize
            msg = f"⚽ GOOOOL!\n🎉 Siz {prize} tanga yutdingiz!"
        else:
            msg = f"⚽ Gol ura olmadingiz!\n😔 {amount} tanga yo'qoldi."
        bot.send_message(message.chat.id, msg)
    elif "Basketbol" in game_type or "🏀" in game_type:
        win = random.choice([True, False])
        if win:
            prize = amount * 2
            user_data[user_id]['balance'] += prize
            msg = f"🏀 Top savatga tushdi!\n🎉 Siz {prize} tanga yutdingiz!"
        else:
            msg = f"🏀 Top savatga tushmadi! {amount} tanga yo'qoldi."
        bot.send_message(message.chat.id, msg)
    bot.send_message(message.chat.id, f"💰 Joriy balansingiz: {user_data[user_id]['balance']} tanga", reply_markup=get_bet_keyboard())

# --- Kunlik bonus ---
def get_random_bonus():
    table = [
        (1, 40), (2, 15), (3, 10), (4, 7), (5, 6), (6, 7),
        (7, 4), (8, 3), (9, 2), (10, 1.5), (15, 1.2), (20, 0.8),
    ]
    r = random.uniform(0, 100)
    acc = 0
    for tanga, prob in table:
        acc += prob
        if r < acc:
            return tanga
    return 1

@bot.message_handler(func=lambda m: m.text == "Kunlik bonus")
def daily_bonus(message):
    user_id = message.from_user.id
    today = datetime.date.today().isoformat()
    user = user_data.setdefault(user_id, {"balance": 20, "last_bonus": "", "referrals": 0, "total_subs": 0, "active_subs": 0, "language": "uz"})
    if user['last_bonus'] == today:
        bot.send_message(message.chat.id, "Siz bugungi kunlik bonusni oldingiz! Ertaga yana urinib ko‘ring.")
        return
    bonus = get_random_bonus()
    user["balance"] += bonus
    user["last_bonus"] = today
    bot.send_message(message.chat.id, f"🎁 Tabriklaymiz! Sizning bugungi bonusingiz: {bonus} tanga.\nJoriy balans: {user['balance']} tanga.")

# --- Buyurtma berish ---
MIN_BALANCE = 20
MIN_ORDER = 10
PRICE_PER_10 = 20

@bot.message_handler(func=lambda m: m.text == "Buyurtma")
def order_start(message):
    user_id = message.from_user.id
    data = user_data.get(user_id, {'balance': 0})
    balans = data['balance']
    text = f"🧾 Hisobingiz: {balans} tanga\n"
    if balans < MIN_BALANCE:
        text += (
            "⚠️ Buyurtma berish uchun hisobingizda mablag' yetarli emas!\n\n"
            f"⚡ Buyurtma berish uchun hisobingizda kamida {MIN_BALANCE} tanga bo'lishi kerak!"
        )
        markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
        markup.add("📦 Mablag' yig'ish")
        markup.add("🏦 Hisob to'ldirish")
        markup.add("🔙 Menyu")
        bot.send_message(message.chat.id, text, reply_markup=markup)
    else:
        text += (
            "Nechta obunachi buyurtma bermoqchisiz?\n"
            f"Eng kamida {MIN_ORDER} ta obunachi buyurtma qilishingiz mumkin.\n"
            f"Har 10 ta obunachi = {PRICE_PER_10} tanga."
        )
        msg = bot.send_message(message.chat.id, text, reply_markup=types.ReplyKeyboardRemove())
        bot.register_next_step_handler(msg, process_order_count)

def process_order_count(message):
    user_id = message.from_user.id
    try:
        count = int(message.text)
        if count < MIN_ORDER:
            bot.send_message(message.chat.id, f"Eng kamida {MIN_ORDER} ta obunachi buyurtma qilishingiz mumkin.")
            return
        if count % 10 != 0:
            bot.send_message(message.chat.id, "Faqat 10 lik son kiriting (10, 20, 30...)!")
            return
        total_price = (count // 10) * PRICE_PER_10
        if user_data[user_id]['balance'] < total_price:
            bot.send_message(message.chat.id, f"Hisobingizda yetarli tanga yo‘q! Narx: {total_price} tanga.")
            return
        markup = types.InlineKeyboardMarkup()
        markup.add(types.InlineKeyboardButton("✅ Buyurtma berish", callback_data=f"confirm_order:{count}:{total_price}"))
        markup.add(types.InlineKeyboardButton("❌ Bekor qilish", callback_data="cancel_order"))
        bot.send_message(
            message.chat.id,
            f"{count} ta obunachi uchun narx: {total_price} tanga.\nBuyurtma berilsinmi?",
            reply_markup=markup
        )
    except ValueError:
        bot.send_message(message.chat.id, "Iltimos, to‘g‘ri raqam kiriting!")

@bot.callback_query_handler(func=lambda call: call.data.startswith("confirm_order:"))
def confirm_order(call):
    global order_counter
    user_id = call.from_user.id
    _, count, total_price = call.data.split(":")
    count = int(count)
    total_price = int(total_price)
    if user_data[user_id]['balance'] < total_price:
        bot.answer_callback_query(call.id, "Hisobingizda yetarli tanga yo‘q!", show_alert=True)
        return
    user_data[user_id]['balance'] -= total_price
    order_counter += 1
    # Buyurtma bazaga (ro‘yxatga) yoziladi
    order = {
        "order_id": order_counter,
        "owner_id": user_id,
        "name": f"Kanal {order_counter}",
        "username": f"@user{user_id}",
        "channel_url": f"https://t.me/channel_{order_counter}",
        "amount": count,
        "done": 0,
        "workers": []
    }
    orders.append(order)
    bot.edit_message_text(
        f"✅ Buyurtma qabul qilindi!\n{count} ta obunachi uchun {total_price} tanga yechildi.",
        call.message.chat.id, call.message.message_id
    )

@bot.callback_query_handler(func=lambda call: call.data == "cancel_order")
def cancel_order(call):
    bot.edit_message_text("❌ Buyurtma bekor qilindi.", call.message.chat.id, call.message.message_id)

# --- Obuna bo'lish ---
@bot.message_handler(func=lambda m: m.text == "Obuna bo'lish")
def show_orders(message):
    user_id = message.from_user.id
    for order in orders:
        if user_id in order["workers"] or user_id == order["owner_id"]:
            continue  # O'zining buyurtmasi va bajarganlar ko‘rmaydi
        if order["done"] >= order["amount"]:
            continue  # Tugagan buyurtmalar chiqmaydi
        text = (
            f"🆔 ID Raqami: {order['order_id']}\n"
            f"📋 Nomi: {order['name']}\n"
            f"📌 Buyurtma soni: {order['amount']}\n"
            f"✅ Bajarildi: {order['done']}\n"
            f"🔑 Username: {order['username']}\n\n"
            "❗ Kanalga obuna bo'ling va «✅ Obuna bo'ldim» tugmasiga bosing.\n"
            "💰 Kanalga obuna bo'lganingiz uchun 4 tanga beriladi!"
        )
        markup = types.InlineKeyboardMarkup()
        markup.add(types.InlineKeyboardButton("👀 Kanalga o'tish", url=order['channel_url']))
        markup.add(types.InlineKeyboardButton("✅ Obuna bo'ldim", callback_data=f"sub_done:{order['order_id']}"))
        bot.send_message(message.chat.id, text, reply_markup=markup)
        return
    bot.send_message(message.chat.id, "Hozircha aktiv buyurtmalar yo‘q.")

@bot.callback_query_handler(func=lambda call: call.data.startswith("sub_done:"))
def after_subscription(call):
    user_id = call.from_user.id
    order_id = int(call.data.split(":")[1])
    for order in orders:
        if order["order_id"] == order_id:
            if user_id in order["workers"]:
                bot.answer_callback_query(call.id, "Siz allaqachon bu buyurtmani bajargansiz.", show_alert=True)
                return
            if order["done"] >= order["amount"]:
                bot.answer_callback_query(call.id, "Bu buyurtma tugagan!", show_alert=True)
                return
            order["workers"].append(user_id)
            order["done"] += 1
            user_data.setdefault(user_id, {"balance": 20, "referrals": 0, "total_subs": 0, "active_subs": 0, "last_bonus": "", "language": "uz"})
            user_data[user_id]["balance"] += 4
            bot.answer_callback_query(call.id, "✅ Obuna tasdiqlandi, 4 tanga hisobingizga qo‘shildi!", show_alert=True)
            # Buyurtma tugasa, boshqa foydalanuvchilarga ko‘rinmaydi
            return
    bot.answer_callback_query(call.id, "Buyurtma topilmadi!", show_alert=True)

# --- Botni ishga tushirish ---
print("Bot ishga tushdi!")
bot.polling(none_stop=True)
