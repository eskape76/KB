---
title: 'Apple Mail: последние письма и сохранение вложений (AppleScript)'
tags:
- почта
visibility: private
---

# Apple Mail: последние письма и сохранение вложений (AppleScript)

## Описание

Два шаблона AppleScript для Apple Mail: список последних N писем ящика «Входящие» нужного аккаунта (дата, отправитель, тема) и чтение письма с сохранением вложений во временный каталог. Номер аккаунта (`item 3`) и `N` — подставить.

**Когда применять:** Достать письма и вложения (чеки, счета) из почты Exchange через Mail.app (`osascript`).

**Ключевые слова:** Apple Mail, AppleScript, osascript, Exchange, вложения, сохранить вложение, входящие

**Источник:** `global/docs/kassovye-cheki-pochta-avansovye-otchety-cvp.md` — «Шаблон: последние письма», «Шаблон: тело + вложения»

## Код

### Последние письма

```applescript
tell application "Mail"
  set a to item 3 of (every account) -- Exchange evgeniy.karasev@…
  set mbox to mailbox "Входящие" of a
  set msgs to messages of mbox
  set lim to 40
  if (count of msgs) < lim then set lim to (count of msgs)
  set outText to ""
  repeat with i from 1 to lim
    set m to item i of msgs
    set outText to outText & i & ". " & (date received of m as string) & " | " & (sender of m) & " | " & (subject of m) & linefeed
  end repeat
  return outText
end tell
```

### Тело письма и вложения

```applescript
set workDir to "/tmp/mail_check_extract"
do shell script "mkdir -p " & quoted form of workDir
tell application "Mail"
  set a to item 3 of (every account)
  set m to message N of (mailbox "Входящие" of a) -- N из списка выше
  set outText to "from: " & (sender of m) & linefeed & "subj: " & (subject of m) & linefeed & (content of m) & linefeed
  repeat with att in (mail attachments of m)
    set nm to name of att
    save att in POSIX file (workDir & "/" & nm)
    set outText to outText & "saved: " & nm & linefeed
  end repeat
  return outText
end tell
```
