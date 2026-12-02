# Dear-Melisa
import tkinter as tk
from tkinter import messagebox, filedialog

# ==========================================
# DEAR MELISA, FROM BAMZ
# ==========================================

root = tk.Tk()
root.title("A Sincere Apology for Melisa ♡")
root.geometry("900x750")
root.minsize(700, 600)
root.configure(bg="#FCE4EC")

BG = "#FCE4EC"
DARK_PINK = "#C2185B"
WHITE = "#FFFFFF"
TEXT = "#60404F"

# ==========================================
# HEADER
# ==========================================

header = tk.Frame(root, bg=BG)
header.pack(pady=20)

tk.Label(
header,
text="♡ DEAR MELISA ♡",
font=("Georgia", 28, "bold"),
fg=DARK_PINK,
bg=BG
).pack()

tk.Label(
header,
text="A thousand words, one sincere apology.",
font=("Georgia", 12, "italic"),
fg=TEXT,
bg=BG
).pack(pady=5)

tk.Label(
header,
text="✧･ﾟ: ✧･ﾟ: ♡ :･ﾟ✧:･ﾟ✧",
font=("Georgia", 14),
fg=DARK_PINK,
bg=BG
).pack()

# ==========================================
# APOLOGY ESSAY
# ==========================================

letter = """Dear Melisa,

I honestly don't know where to begin because I know that what I did was wrong, and I know that a simple apology might
not be enough to make you feel better. But I still want to write this letter because I want you to understand how
genuinely sorry I am for everything that happened.

Melisa, pasayloa gyud ko sa akong mga gipang-chat nimo. I know nga lain kaayo to akong mga words, and I know nga wala to
nimo deserve. I also want to apologize for saying "pakyo" to you. Kabalo ko nga disrespectful kaayo to, and I shouldn't
have said something like that, especially to someone nga wala man unta angay ing-anaon. I know that those words were
hurtful, and I take full responsibility for saying them.

Wala koy excuse sa akong gibuhat. Even if I was angry, emotional, frustrated, or upset at that moment, it doesn't give
me the right to talk to you that way. I should have controlled my emotions instead of letting them affect the way I
treated you. I should have thought carefully before sending those messages. I should have chosen better words instead of
saying things that could hurt you.

I'm really sorry kung napafeel tika nga wala koy respeto nimo. I'm sorry if my messages made you feel disrespected,
unimportant, or unappreciated. I know nga sakit kaayo makadawat ug ing-ana nga words, especially when you weren't
expecting someone to speak to you that way. I understand nga basin nasakitan ka, na-disappoint, or nausab imong
pagtan-aw sa akoa because of what I said.

Honestly, I regret sending those messages. If I could go back to that moment, I would choose to stay calm, think
properly, and communicate with you in a respectful way. I wish I had paused for a moment instead of allowing my emotions
to take over. But I know nga dili na nako mabawi ang mga words nga akong nasulti. All I can do now is acknowledge my
mistakes and learn from them.

I don't want to make this apology sound like I'm only saying sorry because of the consequences of my actions. I'm
apologizing because I genuinely understand that I was wrong. Dili dapat ing-ana akong pagtrato nimo, regardless of what
I was feeling at that time. You didn't deserve to receive those disrespectful messages from me.

I know nga ang respeto importante kaayo, and I failed to show that to you. I should have known better. Being upset
doesn't mean I can insult someone. Having a bad day doesn't give me permission to hurt another person's feelings. I need
to understand that my words have consequences, and I should be more responsible for everything I say.

I'm also sorry if I made you question whether I genuinely respect and appreciate you. I never should have allowed myself
to speak to you in such a disrespectful manner. I know that saying sorry cannot automatically erase what happened, but I
hope you can see that I am acknowledging what I did instead of pretending that it wasn't a big deal.

I don't expect you to forgive me immediately, Melisa. I know that you might still be hurt or disappointed, and I
completely understand that. Dili tika pugson nga mag okay dayon ta just because I apologized. You have every right to
feel what you feel, and I will respect that. If you need time and space, I understand.

I also don't want to keep repeating the same mistakes and then simply apologize afterward. I want to learn how to
control my emotions, think before I speak, and communicate properly whenever something bothers me. I want to become more
mature and understand that being respectful is important even when things don't go the way I want them to.

I'm sorry for making you experience that side of me. I'm sorry for the disrespectful words, the hurtful messages, and
especially for saying something that I should never have said to you. I know I cannot change what happened, but I can
change how I act moving forward.

Melisa, I hope you know that this letter comes from a place of genuine regret. I am not asking you to forget everything
overnight. I am not asking you to pretend that nothing happened. I simply want to apologize and let you know that I
recognize how wrong my actions were.

I appreciate you, and I don't want to take your feelings for granted. I should have treated you with kindness and
respect from the beginning. I know that I cannot demand another chance, but I hope that someday I can show through my
actions that I have learned from this mistake.

Once again, I'm deeply sorry, Melisa. Pasayloa gyud ko sa tanan nakong gipang-chat nimo, especially sa akong pag-ingon
og "pakyo" and about imoha pastnimo. I know nga dili to sakto, dili to respectful, and dili to angay isulti. I sincerely
regret it.

I hope you take care of yourself. I hope you find peace even after what happened, and I hope you never feel that you
have to accept disrespect from anyone.

Thank you for taking the time to read this very long message. I know I made a mistake, and I am willing to accept the
responsibility for it.

I'm truly sorry, Melisa. I hope someday you can forgive me, but until then, I will respect your feelings and your
decision.

With genuine sincerity,

Bamz ♡

"Sorry is not just a word. It is the willingness to recognize your mistakes and do better."

"""

# ==========================================
# LETTER DISPLAY
# ==========================================

main_frame = tk.Frame(
root,
bg=WHITE,
highlightbackground="#F8BBD0",
highlightthickness=3
)
main_frame.pack(padx=25, pady=15, fill="both", expand=True)

scrollbar = tk.Scrollbar(main_frame)
scrollbar.pack(side="right", fill="y")

letter_box = tk.Text(
main_frame,
font=("Georgia", 12),
bg=WHITE,
fg=TEXT,
wrap="word",
padx=30,
pady=25,
spacing1=6,
spacing2=4,
spacing3=10,
relief="flat",
yscrollcommand=scrollbar.set
)

letter_box.pack(side="left", fill="both", expand=True)
scrollbar.config(command=letter_box.yview)

letter_box.insert("1.0", letter)
letter_box.config(state="disabled")

# ==========================================
# BUTTON FUNCTIONS
# ==========================================

def copy_letter():
root.clipboard_clear()
root.clipboard_append(letter)
root.update()

messagebox.showinfo(
"Copied ♡",
"Your apology letter has been copied!"
)


def save_letter():
filename = filedialog.asksaveasfilename(
title="Save Apology Letter",
defaultextension=".txt",
initialfile="Dear_Melisa_From_Bamz.txt",
filetypes=[("Text Files", "*.txt")]
)

if filename:
with open(filename, "w", encoding="utf-8") as file:
file.write(letter)

messagebox.showinfo(
"Successfully Saved ♡",
"Your letter for Melisa has been saved!"
)


# ==========================================
# BUTTON DESIGN
# ==========================================

button_frame = tk.Frame(root, bg=BG)
button_frame.pack(pady=15)

def make_button(text, command):
return tk.Button(
button_frame,
text=text,
command=command,
font=("Georgia", 11, "bold"),
bg=DARK_PINK,
fg=WHITE,
activebackground="#AD1457",
activeforeground=WHITE,
relief="flat",
cursor="hand2",
padx=25,
pady=12
)

make_button("♡ COPY LETTER", copy_letter).grid(
row=0, column=0, padx=10
)

make_button("♡ SAVE LETTER", save_letter).grid(
row=0, column=1, padx=10
)

# ==========================================
# FOOTER
# ==========================================

tk.Label(
root,
text="Written with regret, honesty, and sincerity. ♡",
font=("Georgia", 10, "italic"),
fg=DARK_PINK,
bg=BG
).pack(pady=12)

# ==========================================
# RUN APPLICATION
# ==========================================

root.mainloop()
