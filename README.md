from telegram import Update
from telegram.ext import Application, MessageHandler, ContextTypes, filters

TOKEN = "8778048001:AAEIvVafUWSjQUdfdRHSLyR1HNmDibsLYQA"

async def reverse(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(update.message.text[::-1])

app = Application.builder().token(TOKEN).build()
app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, reverse))

print("Bot ishga tushdi...")
app.run_polling()
