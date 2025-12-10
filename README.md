# random_battle_bot_fixed_v2.py
# Полный рабочий бот Random Battle — версия с исправлениями (игры, слоты, админка, донаты, репорты, перерождения)
# ВАЖНО: Замените TOKEN, DEVELOPER_ID, PERMANENT_ADMIN_ID перед запуском.

import logging
import time
import datetime
import random
import secrets
import sqlite3
import threading
import html
from typing import Optional

from telebot import TeleBot, types

# ---------------- CONFIG ----------------
TOKEN = "YOUR_TOKEN_HERE"            # <- Замените
DEVELOPER_ID = 123456789            # <- Замените
PERMANENT_ADMIN_ID = 7501838776     # <- Замените
ADMIN_PASSWORD = "Abdu101010"
DEPUTY_DEFAULT_PASSWORD = "Abdu123123123"

DONATION_RATE = 60  # 1 KZT -> in-game units multiplier

# ---------------- Logging ----------------
logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")
logger = logging.getLogger("random_battle")

# ---------------- Bot init ----------------
bot = TeleBot(TOKEN, parse_mode="HTML")

# ---------------- Database ----------------
conn = sqlite3.connect("random_battle_v2.db", check_same_thread=False)
cursor = conn.cursor()

cursor.executescript("""
CREATE TABLE IF NOT EXISTS users (
    user_id INTEGER PRIMARY KEY,
    user_name TEXT,
    money INTEGER DEFAULT 5000,
    rebirths INTEGER DEFAULT 0,
    last_bonus INTEGER DEFAULT 0,
    slots_count INTEGER DEFAULT 1,
    luck INTEGER DEFAULT 0,
    start_time INTEGER DEFAULT (strftime('%s','now')),
    last_claim INTEGER DEFAULT (strftime('%s','now')),
    last_daily INTEGER DEFAULT 0
);

CREATE TABLE IF NOT EXISTS characters (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    owner_id INTEGER,
    name TEXT,
    category TEXT,
    cost INTEGER,
    income_per_min INTEGER
);

CREATE TABLE IF NOT EXISTS replays (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    action TEXT,
    time INTEGER
);

CREATE TABLE IF NOT EXISTS reports (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    message TEXT,
    time INTEGER
);

CREATE TABLE IF NOT EXISTS donations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    amount_kzt INTEGER,
    message TEXT,
    time INTEGER,
    approved INTEGER DEFAULT 0,
    approved_by INTEGER,
    approved_time INTEGER,
    credited_amount INTEGER
);

CREATE TABLE IF NOT EXISTS mutes (
    user_id INTEGER PRIMARY KEY,
    until INTEGER DEFAULT 0
);

CREATE TABLE IF NOT EXISTS bans (
    user_id INTEGER PRIMARY KEY,
    banned INTEGER DEFAULT 0
);
""")
conn.commit()

# ---------------- Callback store ----------------
CALLBACK_STORE = {}  # key -> {"payload": dict, "time": ts}
CALLBACK_TTL = 60 * 60 * 8  # 8 hours

def make_callback(payload: dict) -> str:
    key = secrets.token_hex(8)
    CALLBACK_STORE[key] = {"payload": payload, "time": int(time.time())}
    return key

def resolve_callback(key: str) -> Optional[dict]:
    now = int(time.time())
    stale = [k for k,v in CALLBACK_STORE.items() if now - v["time"] > CALLBACK_TTL]
    for k in stale:
        CALLBACK_STORE.pop(k, None)
    entry = CALLBACK_STORE.get(key)
    return entry["payload"] if entry else None

# ---------------- State ----------------
user_saper_games = {}
user_blackjack = {}
pending_reports = set()
pending_donations = set()
pending_agreement = set()
admin_sessions = set()
admin_ids = set([PERMANENT_ADMIN_ID])
deputy_admins = set()
deputy_password = DEPUTY_DEFAULT_PASSWORD

# ---------------- Shop, boxes, extras ----------------
SHOP_CATEGORIES = {
    "Простой": [
        {"name": "Палка копалка", "cost": 5000, "income": 250},
        {"name": "Нуб", "cost": 6500, "income": 350},
        {"name": "Про", "cost": 8000, "income": 500},
    ],
    "Сверх редкий": [
        {"name": "Золотой нубик", "cost": 14500, "income": 1350},
        {"name": "Золотой про", "cost": 16000, "income": 1500},
    ],
    "Эпический": [
        {"name": "Киберниндзя", "cost": 32000, "income": 2900},
    ],
    "Легендарный": [
        {"name": "Хрустальный мудрец", "cost": 52000, "income": 5000},
    ],
    "Секрет": [
        {"name": "Артефакт древних", "cost": 110000, "income": 10000},
    ],
}

EXTRA_CHARACTERS = [
    {"name": "Кошачий бот", "category": "Простой", "cost": 7200, "income": 380},
    {"name": "Механический рыцарь", "category": "Легендарный", "cost": 48000, "income": 4600},
]

BOXES = {
    "Обычный": {"price": 6000, "categories": ["Простой"]},
    "Супер": {"price": 24000, "categories": ["Эпический"]},
    "Легенда": {"price": 45000, "categories": ["Легендарный"]},
    "Хакер": {"price": 75000, "categories": ["Секрет"]},
}

# ---------------- Utilities & DB helpers ----------------
def get_user_row(user_id: int, username: Optional[str]=None):
    cursor.execute("SELECT * FROM users WHERE user_id = ?", (user_id,))
    row = cursor.fetchone()
    if not row:
        now = int(time.time())
        name = username or "Игрок"
        cursor.execute("INSERT INTO users (user_id, user_name, money, start_time, last_claim) VALUES (?, ?, ?, ?, ?)",
                       (user_id, name, 5000, now, now))
        conn.commit()
        cursor.execute("SELECT * FROM users WHERE user_id = ?", (user_id,))
        row = cursor.fetchone()
    return row

def update_money(user_id: int, delta: int):
    cursor.execute("UPDATE users SET money = money + ? WHERE user_id = ?", (delta, user_id))
    conn.commit()

def set_money(user_id: int, amount: int):
    cursor.execute("UPDATE users SET money = ? WHERE user_id = ?", (amount, user_id))
    conn.commit()

def add_character(owner_id: int, name: str, category: str, cost: int, income: int):
    cursor.execute("INSERT INTO characters (owner_id, name, category, cost, income_per_min) VALUES (?, ?, ?, ?, ?)",
                   (owner_id, name, category, cost, income))
    conn.commit()

def remove_all_characters(owner_id: int):
    cursor.execute("DELETE FROM characters WHERE owner_id = ?", (owner_id,))
    conn.commit()

def count_characters(owner_id: int) -> int:
    cursor.execute("SELECT COUNT(*) FROM characters WHERE owner_id = ?", (owner_id,))
    return cursor.fetchone()[0]

def get_characters(owner_id: int):
    cursor.execute("SELECT id, name, category, cost, income_per_min FROM characters WHERE owner_id = ?", (owner_id,))
    return cursor.fetchall()

def find_character_by_name(owner_id: int, name: str):
    cursor.execute("SELECT id FROM characters WHERE owner_id = ? AND name = ?", (owner_id, name))
    return cursor.fetchone()

def add_replay(uid: int, action: str):
    cursor.execute("INSERT INTO replays (user_id, action, time) VALUES (?, ?, ?)", (uid, action, int(time.time())))
    conn.commit()

def is_muted(uid: int) -> bool:
    cursor.execute("SELECT until FROM mutes WHERE user_id = ?", (uid,))
    r = cursor.fetchone()
    if not r:
        return False
    until = r[0]
    if until == -1:
        return True
    if until == 0:
        return False
    return int(time.time()) < int(until)

def set_mute(uid: int, minutes: int):
    if minutes <= 0:
        until = -1
    else:
        until = int(time.time()) + minutes*60
    cursor.execute("INSERT OR REPLACE INTO mutes (user_id, until) VALUES (?, ?)", (uid, until))
    conn.commit()

def unmute(uid: int):
    cursor.execute("DELETE FROM mutes WHERE user_id = ?", (uid,))
    conn.commit()

def is_banned(uid: int) -> bool:
    cursor.execute("SELECT banned FROM bans WHERE user_id = ?", (uid,))
    r = cursor.fetchone()
    if not r:
        return False
    return r[0] == 1

def ban_user(uid: int):
    cursor.execute("INSERT OR REPLACE INTO bans (user_id, banned) VALUES (?, ?)", (uid, 1))
    conn.commit()

def unban_user(uid: int):
    cursor.execute("INSERT OR REPLACE INTO bans (user_id, banned) VALUES (?, ?)", (uid, 0))
    conn.commit()

# ---------------- UI helpers ----------------
def main_menu_markup(user_id=None):
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True)
    kb.row('👤 Профиль', '🛒 Магазин', '📦 Боксы')
    kb.row('🧰 База', '🔁 Перерождение', '🎮 Игры')
    kb.row('🎁 Бонус', '📊 Лидерборд', '⚠️ Репорт')
    kb.row('💳 Донат', '💰 Продать')
    kb.row('🔮 Мой раздел', '📰 Скоро')
    if user_id in admin_ids or user_id in admin_sessions or user_id in deputy_admins:
        kb.row('🔒 Админка')
    return kb

def shop_categories_markup():
    kb = types.InlineKeyboardMarkup()
    for cat in SHOP_CATEGORIES.keys():
        cb = make_callback({"cmd": "shop_cat", "cat": cat})
        kb.add(types.InlineKeyboardButton(f"🧾 {cat}", callback_data=cb))
    cb_extra = make_callback({"cmd": "shop_cat", "cat": "Extra"})
    kb.add(types.InlineKeyboardButton("✨ Ещё персонажи", callback_data=cb_extra))
    return kb

def boxes_markup():
    kb = types.InlineKeyboardMarkup()
    for k, v in BOXES.items():
        cb = make_callback({"cmd": "buy_box", "box": k})
        kb.add(types.InlineKeyboardButton(f"🎁 {k} — {v['price']}$", callback_data=cb))
    return kb

def games_menu_markup():
    kb = types.InlineKeyboardMarkup()
    kb.add(types.InlineKeyboardButton("🧨 Сапёр", callback_data=make_callback({"cmd":"game","game":"saper"})))
    kb.add(types.InlineKeyboardButton("🃏 Блэкджек", callback_data=make_callback({"cmd":"game","game":"bj"})))
    kb.add(types.InlineKeyboardButton("🎲 Lucky Dice", callback_data=make_callback({"cmd":"game","game":"dice"})))
    kb.add(types.InlineKeyboardButton("🎰 Слоты", callback_data=make_callback({"cmd":"game","game":"slots"})))
    kb.add(types.InlineKeyboardButton("🔜 Скоро (фичи)", callback_data=make_callback({"cmd":"soon","date":"01.01.2026"})))
    return kb

GAME_RULES = (
    "🎮 <b>Random Battle — правила</b>\n\n"
    "1) Начинаешь с 5000$.\n"
    "2) Покупай персонажей — они приносят доход в минуту.\n"
    "3) Перерождение даёт бонусы, но удаляет персонажей.\n"
    "4) Ежедневный бонус: 3000$ + шанс получить персонажа.\n\n"
    "Нажми Согласен, чтобы продолжить, или Отказ — чтобы выйти."
)

# ---------------- Start & help ----------------
@bot.message_handler(commands=['start'])
def cmd_start(message):
    uid = message.from_user.id
    get_user_row(uid, message.from_user.first_name or message.from_user.username)
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True, one_time_keyboard=True)
    kb.row('✅ Согласен', '❌ Отказ')
    bot.send_message(message.chat.id, GAME_RULES, reply_markup=kb)
    pending_agreement.add(uid)

@bot.message_handler(func=lambda m: m.text in ['✅ Согласен', '❌ Отказ'])
def handle_agreement(message):
    uid = message.from_user.id
    if uid not in pending_agreement:
        bot.send_message(message.chat.id, "Главное меню:", reply_markup=main_menu_markup(uid))
        return
    if message.text == '❌ Отказ':
        bot.send_message(message.chat.id, "Игра приостановлена для вас. Чтобы начать снова — /start.")
        pending_agreement.discard(uid)
        return
    pending_agreement.discard(uid)
    bot.send_message(message.chat.id, "👌 Отлично! Игра запущена.", reply_markup=main_menu_markup(uid))

@bot.message_handler(commands=['help'])
def cmd_help(message):
    text = (
        "📚 <b>Команды</b>\n"
        "/start — начать\n"
        "/help — помощь\n"
        "/saper <сумма> — сапёр\n"
        "/bj <сумма> — блэкджек\n"
        "/dice <сумма> <число 1-6> — кубик\n"
        "/slots <сумма> — слоты\n"
    )
    bot.send_message(message.chat.id, text)

# ---------------- Profile ----------------
@bot.message_handler(func=lambda m: m.text == '👤 Профиль')
def profile_view(message):
    uid = message.from_user.id
    row = get_user_row(uid, message.from_user.first_name or message.from_user.username)
    name = row[1]; money = row[2]; rebirths = row[3]; slots_count = row[5]; luck = row[6]; start_time = row[7]
    days = (int(time.time()) - int(start_time)) // (24*3600)
    char_count = count_characters(uid)
    text = (f"👤 <b>Профиль</b>\n\n"
            f"Имя: <b>{html.escape(str(name))}</b>\n"
            f"ID: <code>{uid}</code>\n"
            f"Кошелек: <b>{money}$</b>\n"
            f"Перерождения: {rebirths}\n"
            f"Слоты персонажей: {slots_count}\n"
            f"Персонажи: {char_count}\n"
            f"Дней в игре: {days}\n"
            f"Удача: {luck}%")
    bot.send_message(message.chat.id, text, parse_mode="HTML")

# ---------------- Shop & Boxes handlers ----------------
@bot.message_handler(func=lambda m: m.text == '🛒 Магазин')
def shop_main(message):
    bot.send_message(message.chat.id, "🛒 Выберите категорию персонажей:", reply_markup=shop_categories_markup())

def handle_shop_category(call, payload):
    cat = payload.get("cat")
    uid = call.from_user.id
    if cat == "Extra":
        kb = types.InlineKeyboardMarkup()
        for ex in EXTRA_CHARACTERS:
            cb = make_callback({"cmd":"buy_ex","name":ex["name"]})
            kb.add(types.InlineKeyboardButton(f"🪙 {ex['name']} — {ex['cost']}$ — {ex['income']}/мин", callback_data=cb))
        bot.send_message(call.message.chat.id, "✨ Доп. персонажи:", reply_markup=kb)
        bot.answer_callback_query(call.id)
        return
    items = SHOP_CATEGORIES.get(cat, [])
    if not items:
        cb = make_callback({"cmd":"soon","date":"01.01.2026"})
        kb = types.InlineKeyboardMarkup()
        kb.add(types.InlineKeyboardButton("🔒 Скоро", callback_data=cb))
        bot.send_message(call.message.chat.id, f"Категория: {cat} — пока ничего нет.", reply_markup=kb)
        bot.answer_callback_query(call.id)
        return
    kb = types.InlineKeyboardMarkup()
    for it in items:
        btn_text = f"{it['name']} — {it['cost']}$ — {it['income']}/мин"
        cb = make_callback({"cmd":"buy","cat":cat,"name":it['name']})
        kb.add(types.InlineKeyboardButton(btn_text, callback_data=cb))
    bot.send_message(call.message.chat.id, f"🛍 <b>Категория:</b> {html.escape(cat)}", reply_markup=kb, parse_mode='HTML')
    bot.answer_callback_query(call.id)

def handle_buy_item(call, payload):
    uid = call.from_user.id
    cat = payload.get("cat"); name = payload.get("name")
    item = None
    if cat:
        for it in SHOP_CATEGORIES.get(cat, []):
            if it["name"] == name:
                item = it; break
    if not item:
        for ex in EXTRA_CHARACTERS:
            if ex["name"] == name:
                item = ex; break
    if not item:
        bot.answer_callback_query(call.id, "❌ Товар не найден.")
        return
    row = get_user_row(uid)
    slots_count = row[5]; owned = count_characters(uid)
    if owned >= slots_count:
        bot.answer_callback_query(call.id, f"❌ У вас занято {owned}/{slots_count} слотов.")
        return
    if row[2] < item['cost']:
        bot.answer_callback_query(call.id, "❌ Недостаточно денег.")
        return
    update_money(uid, -item['cost'])
    add_character(uid, item['name'], cat or item.get('category','Простой'), item['cost'], item['income'])
    bot.send_message(call.message.chat.id, f"✅ Вы купили {item['name']} за {item['cost']}$")
    add_replay(uid, f"buy:{item['name']}")
    bot.answer_callback_query(call.id)

def handle_buy_ex(call, payload):
    handle_buy_item(call, {"cat": None, "name": payload.get("name")})

@bot.message_handler(func=lambda m: m.text == '📦 Боксы')
def boxes_view(message):
    bot.send_message(message.chat.id, "📦 Выберите бокс:", reply_markup=boxes_markup())

def handle_buy_box(call, payload):
    box_key = payload.get("box")
    cfg = BOXES.get(box_key)
    if not cfg:
        bot.answer_callback_query(call.id, "❌ Бокс не найден.")
        return
    uid = call.from_user.id
    row = get_user_row(uid)
    if row[2] < cfg['price']:
        bot.answer_callback_query(call.id, "❌ Недостаточно денег.")
        return
    update_money(uid, -cfg['price'])
    pool = []
    for cat in cfg['categories']:
        for c in SHOP_CATEGORIES.get(cat, []):
            pool.append((cat, c))
    for ex in EXTRA_CHARACTERS:
        if ex["category"] in cfg['categories']:
            pool.append((ex["category"], ex))
    if pool:
        cat, item = random.choice(pool)
        add_character(uid, item['name'], cat, item.get('cost', cfg['price']), item.get('income', item.get('income_per_min',0)))
        bot.send_message(call.message.chat.id, f"🎁 Открыт {box_key} — вам выпал персонаж {item['name']} ({item.get('cost',cfg['price'])}$, {item.get('income',0)}/мин).")
        add_replay(uid, f"box:{box_key}:{item['name']}")
    else:
        bot.send_message(call.message.chat.id, "🎁 Открыт бокс, но ничего не найдено.")
    # store purchase record in donations table for audit? Just log in replays
    bot.answer_callback_query(call.id)

# ---------------- Base (passive income) ----------------
@bot.message_handler(func=lambda m: m.text == '🧰 База')
def base_view(message):
    uid = message.from_user.id
    if is_banned(uid):
        bot.send_message(message.chat.id, "⛔ Вы заблокированы.")
        return
    row = get_user_row(uid)
    last_claim = row[8] if row else int(time.time())
    now = int(time.time())
    minutes = (now - last_claim) // 60
    if minutes <= 0:
        bot.send_message(message.chat.id, "🕒 Ничего не накопилось с последней выплаты.")
        return
    chars = get_characters(uid)
    total_per_min = sum([c[4] for c in chars]) if chars else 0
    earned = total_per_min * minutes
    if earned <= 0:
        bot.send_message(message.chat.id, "🧰 У вас нет персонажей.")
        return
    update_money(uid, earned)
    cursor.execute("UPDATE users SET last_claim = ? WHERE user_id = ?", (now, uid))
    conn.commit()
    bot.send_message(message.chat.id, f"🧾 Вы собрали пассивный доход: <b>{earned}$</b> (за {minutes} мин).", parse_mode='HTML')

# ---------------- Rebirths ----------------
REBIRTH_REQS = {
    1: {"money": 10000, "required_char": "Про", "reward_slots": 1, "luck": 2},
    2: {"money": 25000, "required_char": "Золотой про", "reward_slots": 1, "luck": 1},
}
for i in range(3, 11):
    REBIRTH_REQS[i] = {"money": 50000*(i-1), "required_char": None, "reward_slots": 1, "luck": 0}

@bot.message_handler(func=lambda m: m.text == '🔁 Перерождение')
def rebirth_menu(message):
    uid = message.from_user.id
    row = get_user_row(uid)
    current = row[3]
    text = f"🔁 Перерождения — у вас: {current}\n\nДоступные уровни и требования:\n"
    for i in range(1, 6):
        req = REBIRTH_REQS[i]
        req_char = req['required_char'] or "—"
        text += f"{i}) Нужно: {req['money']}$ • Персонаж: {req_char} • +{req['reward_slots']} слот(ов)\n"
    text += "\nИспользуйте команду: /rebirth <уровень>\nПосле перерождения персонажи удаляются, деньги -> 50%."
    bot.send_message(message.chat.id, text)

@bot.message_handler(commands=['rebirth'])
def process_rebirth(message):
    parts = message.text.split()
    if len(parts) != 2 or not parts[1].isdigit():
        bot.send_message(message.chat.id, "Использование: /rebirth <уровень>")
        return
    level = int(parts[1])
    if level < 1 or level > 10:
        bot.send_message(message.chat.id, "Неверный уровень (1-10).")
        return
    uid = message.from_user.id
    row = get_user_row(uid)
    money = row[2]
    current_reb = row[3]
    if level != current_reb + 1:
        bot.send_message(message.chat.id, "Вы можете выполнить только следующее перерождение (по порядку).")
        return
    req = REBIRTH_REQS.get(level)
    if not req:
        bot.send_message(message.chat.id, "Нет данных по этому уровню.")
        return
    if money < req['money']:
        bot.send_message(message.chat.id, f"У вас недостаточно денег: нужно {req['money']}$")
        return
    if req['required_char']:
        ch = find_character_by_name(uid, req['required_char'])
        if not ch:
            bot.send_message(message.chat.id, f"Требуется персонаж: {req['required_char']}")
            return
    remove_all_characters(uid)
    new_money = money // 2
    set_money(uid, new_money)
    cursor.execute("UPDATE users SET rebirths = rebirths + 1, slots_count = slots_count + ?, luck = luck + ? WHERE user_id = ?",
                   (req['reward_slots'], req['luck'], uid))
    conn.commit()
    bot.send_message(message.chat.id, f"🔁 Перерождение {level} выполнено! Деньги: {new_money}$. +{req['reward_slots']} слот(ов).")

# ---------------- Daily bonus ----------------
@bot.message_handler(func=lambda m: m.text == '🎁 Бонус')
def daily_bonus(message):
    uid = message.from_user.id
    row = get_user_row(uid)
    last = row[10]
    now = int(time.time())
    if now - last < 24*3600:
        bot.send_message(message.chat.id, "⏳ Ежедневный бонус доступен раз в 24 часа.")
        return
    update_money(uid, 3000)
    # chance for special character
    if random.random() < 0.15:
        cat = "Сверх редкий"
    else:
        cat = "Простой"
    item = random.choice(SHOP_CATEGORIES[cat])
    add_character(uid, item['name'], cat, item['cost'], item['income'])
    cursor.execute("UPDATE users SET last_daily = ? WHERE user_id = ?", (now, uid))
    conn.commit()
    bot.send_message(message.chat.id, f"🎁 +3000$ и персонаж {item['name']} ({cat}).")

# ---------------- Leaderboard ----------------
@bot.message_handler(func=lambda m: m.text == '📊 Лидерборд')
def leaderboard(message):
    exclude = list(admin_ids | set(deputy_admins))
    if exclude:
        placeholders = ",".join("?" for _ in exclude)
        query = f"SELECT user_name, money, user_id FROM users WHERE user_id NOT IN ({placeholders}) ORDER BY money DESC LIMIT 10"
        cursor.execute(query, tuple(exclude))
    else:
        cursor.execute("SELECT user_name, money, user_id FROM users ORDER BY money DESC LIMIT 10")
    rows = cursor.fetchall()
    text = "📊 <b>Топ игроков по деньгам</b>\n\n"
    medals = ["🥇","🥈","🥉"] + ["🏅"] * 7
    for i, r in enumerate(rows):
        name, money, uid = r
        text += f"{medals[i]} {html.escape(str(name))}: <b>{money}$</b>\n"
    bot.send_message(message.chat.id, text, parse_mode='HTML')

# ---------------- Reports & Donations ----------------
@bot.message_handler(func=lambda m: m.text == '⚠️ Репорт')
def report_cmd(message):
    uid = message.from_user.id
    pending_reports.add(uid)
    bot.send_message(message.chat.id, "⚠️ Напишите сообщение для репорта — оно будет сохранено и отправлено разработчику при следующей проверке.")

@bot.message_handler(func=lambda m: m.text == '💳 Донат')
def donate_menu(message):
    uid = message.from_user.id
    pending_donations.add(uid)
    bot.send_message(message.chat.id,
                     "💳 Чтобы отправить донат через Kaspi, пришлите сообщение в формате:\n\n"
                     "<сумма_в_₸> <комментарий или ссылка на скриншот>\n\n"
                     f"Пример: 5000 скринплатежа\nКурс: 1₸ = {DONATION_RATE} in-game units.\n\nПосле отправки админ проверит и подтвердит.")

@bot.message_handler(func=lambda m: m.text == '🔮 Мой раздел')
def my_section(message):
    uid = message.from_user.id
    # Personal section — показываем персональные активы и предстоящие фичи
    row = get_user_row(uid)
    money = row[2]
    chars = get_characters(uid)
    text = f"🔮 <b>Мой раздел</b>\n\nДеньги: <b>{money}$</b>\nПерсонажи: {len(chars)}\n\n<b>Личные задачи / Прогресс:</b>\n• Выполните ежедневный бонус\n• Соберите базу\n\nНиже — ваши персонажи:\n"
    for c in chars:
        text += f"— {c[1]} ({c[2]}) — {c[4]}/мин\n"
    bot.send_message(message.chat.id, text, parse_mode='HTML')

@bot.message_handler(func=lambda m: m.text == '📰 Скоро')
def soon_view(message):
    text = ("🔜 <b>Скоро в боте</b>\n\n"
            "• 🎰 Расширенные Слоты — режим турниров (открытие: 01.01.2026)\n"
            "• 🌐 Профили игроков (открытие: 15.01.2026)\n"
            "• 🛡️ PvP арена (открытие: 01.02.2026)\n")
    bot.send_message(message.chat.id, text, parse_mode='HTML')

# ---------------- Games: Saper, Blackjack, Dice, Slots ----------------
# -- Saper
def create_mines_board(w,h,mines):
    places = random.sample(range(w*h), mines)
    board = [[0]*w for _ in range(h)]
    for p in places:
        x = p % w; y = p // w
        board[y][x] = -1
    for y in range(h):
        for x in range(w):
            if board[y][x] == -1: continue
            cnt = 0
            for dy in (-1,0,1):
                for dx in (-1,0,1):
                    ny, nx = y+dy, x+dx
                    if 0 <= ny < h and 0 <= nx < w and board[ny][nx] == -1:
                        cnt += 1
            board[y][x] = cnt
    return board

def start_mines_game(uid, w,h,mines,bet,max_safe,multiplier):
    board = create_mines_board(w,h,mines)
    visible = [['□']*w for _ in range(h)]
    user_saper_games[uid] = {"board":board,"visible":visible,"w":w,"h":h,"mines":mines,
                             "alive":True,"bet":bet,"chosen":set(),"flag_mode":False,
                             "multiplier":multiplier,"max_safe":max_safe}

def render_mines(uid):
    g = user_saper_games.get(uid)
    if not g: return "Нет активной игры."
    lines = []
    for row in g["visible"]:
        lines.append(" ".join(row))
    return "\n".join(lines)

def flood_open(g,x,y):
    w,h = g["w"], g["h"]
    stack = [(x,y)]
    while stack:
        cx, cy = stack.pop()
        if not (0 <= cx < w and 0 <= cy < h): continue
        if g["visible"][cy][cx] != '□': continue
        val = g["board"][cy][cx]
        g["visible"][cy][cx] = str(val)
        if val == 0:
            for dy in (-1,0,1):
                for dx in (-1,0,1):
                    nx, ny = cx+dx, cy+dy
                    if 0 <= nx < w and 0 <= ny < h and g["visible"][ny][nx] == '□':
                        stack.append((nx, ny))

def open_cell(uid,x,y):
    g = user_saper_games.get(uid)
    if not g or not g["alive"]: return None
    if not (0 <= x < g["w"] and 0 <= y < g["h"]): return None
    if g["visible"][y][x] != '□': return None
    if g["board"][y][x] == -1:
        for yy in range(g["h"]):
            for xx in range(g["w"]):
                if g["board"][yy][xx] == -1:
                    g["visible"][yy][xx] = '💣'
                elif g["visible"][yy][xx] == '□':
                    g["visible"][yy][xx] = str(g["board"][yy][xx])
        g["alive"] = False
        return "boom"
    flood_open(g,x,y)
    return "ok"

def toggle_flag(uid,x,y):
    g = user_saper_games.get(uid)
    if not g or not g["alive"]: return
    cur = g["visible"][y][x]
    if cur == '□': g["visible"][y][x] = '🚩'
    elif cur == '🚩': g["visible"][y][x] = '□'

def build_saper_keyboard(uid):
    g = user_saper_games.get(uid)
    if not g: return None
    kb = types.InlineKeyboardMarkup()
    mode_text = "🚩 Режим: Вкл" if g["flag_mode"] else "🚩 Режим: Выкл"
    kb.add(types.InlineKeyboardButton(mode_text, callback_data=make_callback({"cmd":"saper_toggle_flag"})),
           types.InlineKeyboardButton("💵 Снять выигрыш", callback_data=make_callback({"cmd":"saper_cashout"})),
           types.InlineKeyboardButton("🛑 Остановить", callback_data=make_callback({"cmd":"saper_stop"})))
    for y in range(g["h"]):
        row = []
        for x in range(g["w"]):
            cell = g["visible"][y][x]
            if g["flag_mode"]:
                cb = make_callback({"cmd":"saper_flag","x":x,"y":y})
            else:
                cb = make_callback({"cmd":"saper_pick","x":x,"y":y})
            row.append(types.InlineKeyboardButton(cell, callback_data=cb))
        kb.add(*row)
    return kb

@bot.message_handler(commands=['saper'])
def cmd_saper(message):
    uid = message.from_user.id
    if is_banned(uid):
        bot.send_message(message.chat.id, "⛔ Вы заблокированы.")
        return
    if is_muted(uid):
        bot.send_message(message.chat.id, "🔇 Вы в муте и не можете играть.")
        return
    parts = message.text.split()
    if len(parts) != 2 or not parts[1].isdigit():
        bot.send_message(message.chat.id, "Использование: /saper <сумма>")
        return
    bet = int(parts[1])
    row = get_user_row(uid)
    if row[2] < bet:
        bot.send_message(message.chat.id, "❌ Недостаточно денег.")
        return
    kb = types.InlineKeyboardMarkup()
    kb.add(types.InlineKeyboardButton("🟢 Легко (6x6)", callback_data=make_callback({"cmd":"saper_start","bet":bet,"diff":"easy"})))
    kb.add(types.InlineKeyboardButton("🟡 Средне (7x7)", callback_data=make_callback({"cmd":"saper_start","bet":bet,"diff":"medium"})))
    kb.add(types.InlineKeyboardButton("🔴 Сложно (8x8)", callback_data=make_callback({"cmd":"saper_start","bet":bet,"diff":"hard"})))
    bot.send_message(message.chat.id, f"Выберите сложность (ставка {bet}$):", reply_markup=kb)

# -- Blackjack
def new_deck():
    deck = []
    for _ in range(4):
        for v in range(2, 11):
            deck.append(v)
        deck += [10, 10, 10]  # J Q K
        deck.append(11)  # Ace
    random.shuffle(deck)
    return deck

def calc_hand(cards):
    total = sum(cards)
    aces = cards.count(11)
    while total > 21 and aces:
        total -= 10
        aces -= 1
    return total

@bot.message_handler(commands=['bj'])
def cmd_bj(message):
    uid = message.from_user.id
    if is_banned(uid):
        bot.send_message(message.chat.id, "⛔ Вы заблокированы.")
        return
    if is_muted(uid):
        bot.send_message(message.chat.id, "🔇 Вы в муте.")
        return
    parts = message.text.split()
    if len(parts) != 2 or not parts[1].isdigit():
        bot.send_message(message.chat.id, "Использование: /bj <сумма>")
        return
    bet = int(parts[1])
    row = get_user_row(uid)
    if row[2] < bet:
        bot.send_message(message.chat.id, "Недостаточно денег.")
        return
    update_money(uid, -bet)
    deck = new_deck()
    player = [deck.pop(), deck.pop()]
    dealer = [deck.pop(), deck.pop()]
    user_blackjack[uid] = {"player": player, "dealer": dealer, "deck": deck, "bet": bet}
    bot.send_message(message.chat.id, f"🃏 Ваши карты: {player} (сумма {calc_hand(player)}). Карта дилера: [{dealer[0]}, ?]. Используйте /hit или /stand")

@bot.message_handler(commands=['hit'])
def bj_hit(message):
    uid = message.from_user.id
    game = user_blackjack.get(uid)
    if not game:
        bot.send_message(message.chat.id, "Нет активной игры. Начните /bj <сумма>")
        return
    if not game['deck']:
        game['deck'] = new_deck()
    game['player'].append(game['deck'].pop())
    total = calc_hand(game['player'])
    if total > 21:
        bot.send_message(message.chat.id, f"💥 Перебор: {total}. Вы проиграли.")
        user_blackjack.pop(uid, None)
    else:
        bot.send_message(message.chat.id, f"🃏 Ваши карты: {game['player']} (сумма {total}). /hit или /stand")

@bot.message_handler(commands=['stand'])
def bj_stand(message):
    uid = message.from_user.id
    game = user_blackjack.get(uid)
    if not game:
        bot.send_message(message.chat.id, "Игра не найдена.")
        return
    bet = game['bet']
    player_sum = calc_hand(game['player'])
    dealer = game['dealer']
    deck = game['deck']
    while calc_hand(dealer) < 17:
        if not deck:
            deck = new_deck()
        dealer.append(deck.pop())
    dealer_sum = calc_hand(dealer)
    if dealer_sum > 21 or player_sum > dealer_sum:
        reward = bet * 2
        update_money(uid, reward)
        bot.send_message(message.chat.id, f"🎉 Победа! {player_sum} vs {dealer_sum}. +{reward}$.")
    elif player_sum == dealer_sum:
        update_money(uid, bet)
        bot.send_message(message.chat.id, f"🤝 Ничья: {player_sum} vs {dealer_sum}. Ставка возвращена.")
    else:
        bot.send_message(message.chat.id, f"💥 Проигрыш: {player_sum} vs {dealer_sum}.")
    user_blackjack.pop(uid, None)

# -- Dice
@bot.message_handler(commands=['dice'])
def cmd_dice(message):
    uid = message.from_user.id
    if is_banned(uid):
        bot.send_message(message.chat.id, "⛔ Вы заблокированы.")
        return
    if is_muted(uid):
        bot.send_message(message.chat.id, "🔇 Вы в муте.")
        return
    parts = message.text.split()
    if len(parts) != 3 or not parts[1].isdigit() or not parts[2].isdigit():
        bot.send_message(message.chat.id, "Использование: /dice <сумма> <число 1-6>")
        return
    bet = int(parts[1]); guess = int(parts[2])
    if guess < 1 or guess > 6:
        bot.send_message(message.chat.id, "Число должно быть 1-6.")
        return
    row = get_user_row(uid)
    if row[2] < bet:
        bot.send_message(message.chat.id, "Недостаточно денег.")
        return
    update_money(uid, -bet)
    roll = random.randint(1,6)
    if roll == guess:
        reward = bet * 6
        update_money(uid, reward)
        bot.send_message(message.chat.id, f"🎲 Выпало {roll}. Поздравляем! Вы выиграли {reward}$.")
    else:
        bot.send_message(message.chat.id, f"🎲 Выпало {roll}. К сожалению, вы проиграли ставку {bet}$.")

# -- Slots (новая реализация)
SLOTS_SYMBOLS = ["🍒","🍋","🔔","⭐","7️⃣","🍀"]
SLOTS_PAYOUTS = {
    # symbol: multiplier for 3-in-row, 2-in-row (we'll use len matches)
    "🍒": {3: 5, 2: 2},
    "🍋": {3: 4, 2: 1},
    "🔔": {3: 8, 2: 3},
    "⭐": {3: 10, 2: 4},
    "7️⃣": {3: 50, 2: 10},
    "🍀": {3: 20, 2: 5},
}
@bot.message_handler(commands=['slots'])
def cmd_slots(message):
    uid = message.from_user.id
    if is_banned(uid):
        bot.send_message(message.chat.id, "⛔ Вы заблокированы.")
        return
    if is_muted(uid):
        bot.send_message(message.chat.id, "🔇 Вы в муте.")
        return
    parts = message.text.split()
    if len(parts) != 2 or not parts[1].isdigit():
        bot.send_message(message.chat.id, "Использование: /slots <сумма>")
        return
    bet = int(parts[1])
    row = get_user_row(uid)
    if row[2] < bet:
        bot.send_message(message.chat.id, "Недостаточно денег.")
        return
    # spin
    update_money(uid, -bet)
    reels = [[random.choice(SLOTS_SYMBOLS) for _ in range(3)] for __ in range(3)]  # 3x3
    # check lines (3 rows horizontal)
    total_reward = 0
    lines_text = []
    for r in range(3):
        line = reels[r]
        # count most common symbol in line
        # check 3-in-row
        if line[0] == line[1] == line[2]:
            sym = line[0]
            mult = SLOTS_PAYOUTS.get(sym, {}).get(3, 0)
            reward = bet * mult
            total_reward += reward
            lines_text.append(f"Line {r+1}: {''.join(line)} — {sym} x3 -> +{reward}$")
        else:
            # check 2 adjacent equals (left or right)
            if line[0] == line[1] or line[1] == line[2] or line[0] == line[2]:
                # take the symbol which repeats (prefer middle)
                if line[1] == line[0] or line[1] == line[2]:
                    sym = line[1]
                elif line[0] == line[2]:
                    sym = line[0]
                else:
                    sym = line[0]
                mult = SLOTS_PAYOUTS.get(sym, {}).get(2, 0)
                reward = bet * mult
                total_reward += reward
                lines_text.append(f"Line {r+1}: {''.join(line)} — pair {sym} -> +{reward}$")
            else:
                lines_text.append(f"Line {r+1}: {''.join(line)} — ничего")
    # pay out
    if total_reward > 0:
        update_money(uid, total_reward)
        bot.send_message(message.chat.id, f"🎰 Слоты — результат:\n{lines_text[0]}\n{lines_text[1]}\n{lines_text[2]}\n\n💵 Вы выиграли: {total_reward}$ (ставка {bet}$)")
    else:
        bot.send_message(message.chat.id, f"🎰 Слоты — результат:\n{lines_text[0]}\n{lines_text[1]}\n{lines_text[2]}\n\n❌ Вы проиграли ставку {bet}$")
    add_replay(uid, f"slots:bet{bet}:reward{total_reward}")

# ---------------- Sell characters ----------------
@bot.message_handler(func=lambda m: m.text == '💰 Продать')
def sell_menu(message):
    uid = message.from_user.id
    chars = get_characters(uid)
    if not chars:
        bot.send_message(message.chat.id, "У вас нет персонажей для продажи.")
        return
    kb = types.InlineKeyboardMarkup()
    for c in chars:
        cid, name, cat, cost, income = c
        sell_price = cost // 2
        cb = make_callback({"cmd":"sell_char","cid":cid})
        kb.add(types.InlineKeyboardButton(f"🗑 {name} — продать за {sell_price}$", callback_data=cb))
    bot.send_message(message.chat.id, "Выберите персонажа для продажи:", reply_markup=kb)

def handle_sell_char(call, payload):
    cid = int(payload.get("cid"))
    uid = call.from_user.id
    cursor.execute("SELECT owner_id, name, cost FROM characters WHERE id = ?", (cid,))
    r = cursor.fetchone()
    if not r:
        bot.answer_callback_query(call.id, "Персонаж не найден.")
        return
    owner_id, name, cost = r
    if owner_id != uid:
        bot.answer_callback_query(call.id, "Это не ваш персонаж.")
        return
    sell_price = cost // 2
    cursor.execute("DELETE FROM characters WHERE id = ?", (cid,))
    conn.commit()
    update_money(uid, sell_price)
    bot.send_message(call.message.chat.id, f"✅ Вы продали {name} за {sell_price}$.")
    add_replay(uid, f"sell:{name}:{sell_price}")
    bot.answer_callback_query(call.id)

# ---------------- Generic text handler (reports & donations) ----------------
@bot.message_handler(func=lambda m: True)
def handle_texts(message):
    uid = message.from_user.id
    text = (message.text or "").strip()
    # Donations flow
    if uid in pending_donations:
        parts = text.split(maxsplit=1)
        if not parts or not parts[0].isdigit():
            bot.send_message(message.chat.id, "Неправильный формат. Отправьте: <сумма_в_₸> <комментарий или ссылка>")
            return
        amount_kzt = int(parts[0])
        comment = parts[1] if len(parts) > 1 else ""
        cursor.execute("INSERT INTO donations (user_id, amount_kzt, message, time) VALUES (?, ?, ?, ?)",
                       (uid, amount_kzt, comment, int(time.time())))
        conn.commit()
        pending_donations.discard(uid)
        bot.send_message(message.chat.id, "✅ Донат зарегистрирован и ожидает проверки админом. Спасибо! 🙏")
        add_replay(uid, f"donation_report:{amount_kzt}")
        return
    # Reports
    if uid in pending_reports:
        cursor.execute("INSERT INTO reports (user_id, message, time) VALUES (?, ?, ?)", (uid, text, int(time.time())))
        conn.commit()
        pending_reports.discard(uid)
        bot.send_message(message.chat.id, "✅ Репорт сохранён. Спасибо! Мы проверим его в ближайшее время.")
        add_replay(uid, "report")
        return
    # ignore slash commands
    if message.text and message.text.startswith("/"):
        return
    if is_banned(uid):
        bot.send_message(message.chat.id, "⛔ Вы заблокированы.")
        return
    bot.send_message(message.chat.id, "Главное меню:", reply_markup=main_menu_markup(uid))

# ---------------- Admin UI & commands ----------------
@bot.message_handler(func=lambda m: m.text == '🔒 Админка')
def admin_panel_button(message):
    uid = message.from_user.id
    if uid not in admin_ids and uid not in admin_sessions and uid not in deputy_admins:
        bot.send_message(message.chat.id, "Доступ запрещён.")
        return
    show_admin_panel(message.chat.id, uid)

def show_admin_panel(chat_id, uid):
    kb = types.InlineKeyboardMarkup()
    kb.add(types.InlineKeyboardButton("📥 Донаты (проверка)", callback_data=make_callback({"cmd":"admin","sub":"donations"})))
    kb.add(types.InlineKeyboardButton("📄 Репорты", callback_data=make_callback({"cmd":"admin","sub":"reports"})))
    kb.add(types.InlineKeyboardButton("👥 Пользователи", callback_data=make_callback({"cmd":"admin","sub":"users"})))
    kb.add(types.InlineKeyboardButton("⚙️ Статистика", callback_data=make_callback({"cmd":"admin","sub":"stats"})))
    kb.add(types.InlineKeyboardButton("💸 Начислить деньги", callback_data=make_callback({"cmd":"admin","sub":"credit"})))
    kb.add(types.InlineKeyboardButton("➕ Добавить персонажа", callback_data=make_callback({"cmd":"admin","sub":"add_char"})))
    bot.send_message(chat_id, "✅ Админ панель:", reply_markup=kb)

@bot.message_handler(func=lambda m: m.text and m.text.startswith("/admin"))
def admin_login(message):
    parts = message.text.split()
    if len(parts) != 2 or parts[1] != ADMIN_PASSWORD:
        bot.send_message(message.chat.id, "❌ Неверный пароль (формат: /admin <пароль>).")
        return
    uid = message.from_user.id
    admin_sessions.add(uid)
    show_admin_panel(message.chat.id, uid)

@bot.message_handler(commands=['credit'])
def admin_credit_cmd(message):
    uid = message.from_user.id
    if uid not in admin_ids and uid not in admin_sessions and uid not in deputy_admins:
        bot.send_message(message.chat.id, "Доступ запрещён.")
        return
    parts = message.text.split()
    if len(parts) != 3 or not parts[1].isdigit() or not parts[2].lstrip('-').isdigit():
        bot.send_message(message.chat.id, "Использование: /credit <user_id> <amount>")
        return
    target = int(parts[1]); amount = int(parts[2])
    update_money(target, amount)
    bot.send_message(message.chat.id, f"✅ Пользователю {target} начислено {amount}$.")
    try:
        bot.send_message(target, f"💰 Админ начислил вам {amount}$.")
    except:
        pass

@bot.message_handler(commands=['addchar'])
def admin_addchar_cmd(message):
    uid = message.from_user.id
    if uid not in admin_ids and uid not in admin_sessions and uid not in deputy_admins:
        bot.send_message(message.chat.id, "Доступ запрещён.")
        return
    rest = message.text[len("/addchar"):].strip()
    try:
        parts = [p.strip() for p in rest.split("|")]
        target = int(parts[0]); name = parts[1]; category = parts[2]; cost = int(parts[3]); income = int(parts[4])
    except Exception:
        bot.send_message(message.chat.id, "Неправильный формат. Пример: /addchar 123456 | Palka | Простой | 5000 | 250")
        return
    add_character(target, name, category, cost, income)
    bot.send_message(message.chat.id, f"✅ Добавлен персонаж {name} пользователю {target}.")

@bot.message_handler(commands=['mute'])
def admin_mute_cmd(message):
    uid = message.from_user.id
    if uid not in admin_ids and uid not in admin_sessions and uid not in deputy_admins:
        return
    parts = message.text.split()
    if len(parts) != 3 or not parts[1].isdigit() or not parts[2].lstrip('-').isdigit():
        bot.send_message(message.chat.id, "Использование: /mute <user_id> <minutes(0=permanent)>")
        return
    target = int(parts[1]); minutes = int(parts[2])
    set_mute(target, minutes)
    bot.send_message(message.chat.id, f"✅ Пользователь {target} замьючен на {('навсегда' if minutes==0 else str(minutes)+' мин')}.")

@bot.message_handler(commands=['ban'])
def admin_ban_cmd(message):
    uid = message.from_user.id
    if uid not in admin_ids and uid not in admin_sessions and uid not in deputy_admins:
        return
    parts = message.text.split()
    if len(parts) != 2 or not parts[1].isdigit():
        bot.send_message(message.chat.id, "Использование: /ban <user_id>")
        return
    target = int(parts[1])
    ban_user(target)
    bot.send_message(message.chat.id, f"✅ Пользователь {target} заблокирован.")

# ---------------- Reports dispatcher ----------------
def reports_dispatcher():
    while True:
        try:
            cursor.execute("SELECT id, user_id, message, time FROM reports ORDER BY time ASC")
            rows = cursor.fetchall()
            if rows:
                text = "📨 Новые репорты пользователей:\n\n"
                for r in rows:
                    rid, uid, msg, t = r
                    timestr = datetime.datetime.fromtimestamp(t).strftime('%Y-%m-%d %H:%M:%S')
                    text += f"#{rid} — user:{uid} — {timestr}\n{msg}\n\n"
                try:
                    bot.send_message(DEVELOPER_ID, text)
                except Exception as e:
                    logger.warning("Не удалось отправить репорты разработчику: %s", e)
                cursor.execute("DELETE FROM reports")
                conn.commit()
        except Exception as e:
            logger.exception("Ошибка в dispatcher'е репортов: %s", e)
        time.sleep(2 * 3600)

threading.Thread(target=reports_dispatcher, daemon=True).start()

# ---------------- Universal callback router ----------------
@bot.callback_query_handler(func=lambda c: True)
def universal_callback_router(call):
    try:
        payload = resolve_callback(call.data)
        if not payload:
            bot.answer_callback_query(call.id, "Кнопка устарела или неактивна.")
            return
        cmd = payload.get("cmd")

        # Shop / Boxes
        if cmd == "shop_cat":
            handle_shop_category(call, payload); return
        if cmd == "buy":
            handle_buy_item(call, payload); return
        if cmd == "buy_ex":
            handle_buy_ex(call, payload); return
        if cmd == "buy_box":
            handle_buy_box(call, payload); return
        if cmd == "sell_char":
            handle_sell_char(call, payload); return
        if cmd == "soon":
            date_str = payload.get("date", "01.01.2026")
            bot.send_message(call.message.chat.id, f"🔜 Откроется: <b>{date_str}</b>", parse_mode='HTML')
            bot.answer_callback_query(call.id); return

        # Games menu
        if cmd == "game":
            g = payload.get("game")
            if g == "saper":
                bot.send_message(call.message.chat.id, "Запустите Сапёр: /saper <сумма>")
            elif g == "bj":
                bot.send_message(call.message.chat.id, "Запустите Блэкджек: /bj <сумма>")
            elif g == "dice":
                bot.send_message(call.message.chat.id, "Lucky Dice: /dice <сумма> <число 1-6>")
            elif g == "slots":
                bot.send_message(call.message.chat.id, "Слоты: /slots <сумма>")
            bot.answer_callback_query(call.id); return

        # Saper callbacks
        if cmd == "saper_start":
            uid = call.from_user.id
            bet = int(payload.get("bet",0)); diff = payload.get("diff","easy")
            row = get_user_row(uid)
            if row[2] < bet:
                bot.answer_callback_query(call.id, "Недостаточно денег.")
                return
            update_money(uid, -bet)
            if diff == "easy":
                start_mines_game(uid, 6,6,6, bet, max_safe=8, multiplier=1.25)
            elif diff == "medium":
                start_mines_game(uid, 7,7,10, bet, max_safe=10, multiplier=1.20)
            else:
                start_mines_game(uid, 8,8,14, bet, max_safe=12, multiplier=1.15)
            kb = build_saper_keyboard(uid)
            bot.send_message(call.message.chat.id, f"🧨 Сапёр запущен! Ставка: {bet}$\n\n{render_mines(uid)}", reply_markup=kb)
            bot.answer_callback_query(call.id); return

        if cmd == "saper_pick":
            uid = call.from_user.id
            x = int(payload.get("x")); y = int(payload.get("y"))
            g = user_saper_games.get(uid)
            if not g:
                bot.answer_callback_query(call.id, "Нет активной игры.")
                return
            res = open_cell(uid, x, y)
            if res == "boom":
                add_replay(uid, f"saper:boom:{g['bet']}")
                bot.send_message(call.message.chat.id, f"💥 Вы подорвались!\n\n{render_mines(uid)}")
                user_saper_games.pop(uid, None)
                bot.answer_callback_query(call.id); return
            elif res == "ok":
                g["chosen"].add((x,y))
                # cashout if reached max_safe
                if len(g["chosen"]) >= g["max_safe"]:
                    payout = int(g["bet"] * (g["multiplier"] ** len(g["chosen"])))
                    update_money(uid, payout)
                    add_replay(uid, f"saper:win_max:{payout}")
                    bot.send_message(call.message.chat.id, f"🎉 Вы собрали максимум! Выплата: {payout}$")
                    user_saper_games.pop(uid, None)
                    bot.answer_callback_query(call.id); return
                kb = build_saper_keyboard(uid)
                try:
                    bot.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=render_mines(uid), reply_markup=kb)
                except:
                    bot.send_message(call.message.chat.id, render_mines(uid), reply_markup=kb)
                bot.answer_callback_query(call.id, "Открыто."); return

        if cmd == "saper_flag":
            uid = call.from_user.id
            x = int(payload.get("x")); y = int(payload.get("y"))
            toggle_flag(uid, x, y)
            kb = build_saper_keyboard(uid)
            try:
                bot.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=render_mines(uid), reply_markup=kb)
            except:
                bot.send_message(call.message.chat.id, render_mines(uid), reply_markup=kb)
            bot.answer_callback_query(call.id); return

        if cmd == "saper_toggle_flag":
            uid = call.from_user.id
            g = user_saper_games.get(uid)
            if not g:
                bot.answer_callback_query(call.id, "Нет игры.")
                return
            g["flag_mode"] = not g.get("flag_mode", False)
            kb = build_saper_keyboard(uid)
            try:
                bot.edit_message_text(chat_id=call.message.chat.id, message_id=call.message.message_id, text=render_mines(uid), reply_markup=kb)
            except:
                bot.send_message(call.message.chat.id, render_mines(uid), reply_markup=kb)
            bot.answer_callback_query(call.id); return

        if cmd in ("saper_cashout","saper_stop"):
            uid = call.from_user.id
            g = user_saper_games.get(uid)
            if not g:
                bot.answer_callback_query(call.id, "Нет игры.")
                return
            n = len(g["chosen"])
            if n == 0:
                payout = g["bet"] if cmd=="saper_cashout" else 0
            else:
                payout = int(g["bet"] * (g["multiplier"] ** n))
            if payout > 0:
                update_money(uid, payout)
            add_replay(uid, f"saper:{cmd}:{payout}")
            bot.send_message(call.message.chat.id, f"💵 Выплата: {payout}$ (безопасных: {n})")
            user_saper_games.pop(uid, None)
            bot.answer_callback_query(call.id); return

        # Admin inline
        if cmd == "admin":
            sub = payload.get("sub"); uid = call.from_user.id
            if uid not in admin_ids and uid not in admin_sessions and uid not in deputy_admins:
                bot.answer_callback_query(call.id, "Доступ запрещён.")
                return
            if sub == "donations":
                cursor.execute("SELECT id, user_id, amount_kzt, message, approved FROM donations ORDER BY time DESC LIMIT 20")
                rows = cursor.fetchall()
                if not rows:
                    bot.send_message(call.message.chat.id, "Нет донатов.")
                    bot.answer_callback_query(call.id); return
                text = "📥 Донаты (последние):\n\n"
                kb = types.InlineKeyboardMarkup()
                for r in rows:
                    did, u, amt, msg, apr = r
                    text += f"#{did} — {u} — {amt}₸ — {'✅' if apr else '❌'}\n"
                    if not apr:
                        kb.add(types.InlineKeyboardButton(f"Подтвердить #{did}", callback_data=make_callback({"cmd":"approve_donation_inl","did":did})))
                bot.send_message(call.message.chat.id, text, reply_markup=kb)
                bot.answer_callback_query(call.id); return
            if sub == "reports":
                cursor.execute("SELECT id, user_id, message, time FROM reports ORDER BY time DESC LIMIT 50")
                rows = cursor.fetchall()
                if not rows:
                    bot.send_message(call.message.chat.id, "Нет репортов.")
                    bot.answer_callback_query(call.id); return
                text = "📄 Репорты:\n\n"
                for r in rows:
                    rid,u,msg,t = r
                    ts = datetime.datetime.fromtimestamp(t).strftime("%Y-%m-%d %H:%M:%S")
                    text += f"#{rid} — {u} — {ts}\n{msg}\n\n"
                bot.send_message(call.message.chat.id, text)
                bot.answer_callback_query(call.id); return
            if sub == "users":
                cursor.execute("SELECT user_id, user_name, money FROM users ORDER BY money DESC LIMIT 50")
                rows = cursor.fetchall()
                text = "👥 Топ пользователей:\n\n"
                for r in rows:
                    uid_, name, money = r
                    text += f"{uid_} — {html.escape(str(name))} — {money}$\n"
                bot.send_message(call.message.chat.id, text)
                bot.answer_callback_query(call.id); return
            if sub == "stats":
                cursor.execute("SELECT COUNT(*) FROM users"); total_users = cursor.fetchone()[0]
                cursor.execute("SELECT SUM(money) FROM users"); total_money = cursor.fetchone()[0] or 0
                cursor.execute("SELECT COUNT(*) FROM donations WHERE approved=0"); pending = cursor.fetchone()[0]
                bot.send_message(call.message.chat.id, f"📈 Пользователей: {total_users}\nВсего денег: {total_money}$\nОжидающих донатов: {pending}")
                bot.answer_callback_query(call.id); return

        if cmd == "approve_donation_inl":
            uid = call.from_user.id
            if uid not in admin_ids and uid not in admin_sessions and uid not in deputy_admins:
                bot.answer_callback_query(call.id, "Доступ запрещён.")
                return
            did = int(payload.get("did"))
            cursor.execute("SELECT id, user_id, amount_kzt, approved FROM donations WHERE id = ?", (did,))
            r = cursor.fetchone()
            if not r:
                bot.answer_callback_query(call.id, "Донат не найден.")
                return
            _, target_uid, amount_kzt, approved = r
            if approved:
                bot.answer_callback_query(call.id, "Уже подтверждён.")
                return
            credited = amount_kzt * DONATION_RATE
            update_money(target_uid, credited)
            cursor.execute("UPDATE donations SET approved = 1, approved_by = ?, approved_time = ?, credited_amount = ? WHERE id = ?",
                           (uid, int(time.time()), credited, did))
            conn.commit()
            bot.send_message(call.message.chat.id, f"✅ Донат #{did} подтверждён. {credited}$ начислено пользователю {target_uid}.")
            try:
                bot.send_message(target_uid, f"🎉 Ваш донат ({amount_kzt}₸) подтверждён. Вам начислено {credited}$. Спасибо!")
            except:
                pass
            bot.answer_callback_query(call.id); return

        # fallback
        bot.answer_callback_query(call.id, "Кнопка обработана.")
    except Exception as e:
        logger.exception("Ошибка в callback router: %s", e)
        try:
            bot.answer_callback_query(call.id, "Ошибка обработки кнопки.")
        except:
            pass

# ---------------- Start polling ----------------
if __name__ == "__main__":
    logger.info("Бот запущен (v2).")
    bot.infinity_polling(timeout=60, long_polling_timeout=60)
