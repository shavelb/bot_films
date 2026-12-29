# bot_films
проект - бот рекомендующий фильмы.
основные команды: /help, /start, /random, /search
/start - запуск бота, первое сообщение с объяснением функций
/random - выдача рандомного фильма из всего списка
/search - поиск фильма по названию

1 этап:
добавление библиотек(import telebot, random), создание бота(token = "",)
основных функций:
@bot.message_handler(commands=['help', 'start'])
  def send_welcome(message):
      bot.reply_to(message, "приветсвенное сообщение")
@bot.message_handler(commands=['random'])
  def send_message(message):
    ...
