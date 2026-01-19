To add channel, you need to create json file with file name `POC GLOBAL COMMUNITY.json`

json structure, `"code"` is not necessary
```json
[
  {
    "name" : "COMMUNITY",
    "id" : "",
    "channels" : [
      {
        "name": "GLOBETALK",
        "id": "GLOBETALK",
        "code": "1"
      }
    ]
  },
  {
    "name": "AMERICA",
    "id": "POC-AMERICA",
    "code": "1"
  },
  {
    "name": "MALAYSIA",
    "id": "POC-MALAYSIA",
    "code": "60"
  },
  {
    "name": "AUSTRALIA",
    "id": "POC-AUSTRALIA",
    "code": "61"
  },
  {
    "name": "INDONESIA",
    "id": "https://portal.pocindonesia.com/api/channel/",
    "code": "62"
  }
]
```

Sub channels can be **channels** key
```json
{
    "name" : "COMMUNITY",
    "id" : "",
    "channels" : [
      {
        "name": "GLOBETALK",
        "id": "GLOBETALK",
        "code": "1"
      }
    ]
  }
```
or url, if you wan to link to your own channel repository
```json
{
    "name": "INDONESIA",
    "id": "https://portal.pocindonesia.com/api/channel/",
    "code": "62"
  }
```

**name** is what you see in the apps,    
but **id** is the Channel name in Zello apps,   
This **id** is case sensitive, if your real channel name **POC INDONESIA** but you put **PoC Indonesia**, you can talk, but cannot listen, sometime you cannot talk, but can listen.

just put `POC GLOBAL COMMUNITY.json` to root memory card

<img width="443" height="212" alt="Screenshot 2026-01-19 at 15 56 58" src="https://github.com/user-attachments/assets/5dab8055-c10a-4f0d-bdb3-64af19bec2fd" />


but if your POC Radio don't have Android File Transfer Feature, then you need to use adb command
```bash
adb push "POC GLOBAL COMMUNITY.json" /sdcard/
```

you can use my json editor for simple list channel

https://zello.ibnux.com/channels/
