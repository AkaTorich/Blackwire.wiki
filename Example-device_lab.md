# device_lab

**Устройства и уязвимости** · _Devices and vulnerabilities_

Пример из SDK / SDK example: [`sdk/examples/device_lab`](https://github.com/AkaTorich/Blackwire/tree/main/sdk/examples/device_lab). Как подключить — [Пакет SDK](Пакет-SDK) · How to use — [SDK package](SDK-package).

## camera_payload.adr

```python
# camera_payload.adr — готовый эксплоит для игровой механики overflow
# camera_payload.adr — a ready-made exploit for the overflow game mechanic
# Исходник доступен для изучения и изменения в редакторе Blackwire.
# The source can be studied and changed in the Blackwire editor.

# Строка на языке игры. / A string in the game language.
def tr(ru, en):
    if sys.lang() == "en":
        return en
    return ru

if len(sys.args) < 2:
    print(tr("Использование: camera_payload.adr адрес [id уязвимости]", "Usage: camera_payload.adr address [vulnerability id]"))
    print(tr("Поиск цели: probe адрес; подсказки: research адрес id", "Find a target: probe address; hints: research address id"))
    exit(1)
try:
    address = sys.args[1]
    selector = sys.args[2] if len(sys.args) > 2 else null
    profile = net.research(address, selector)
    if profile["kind"] != "overflow":
        print(tr("Инструмент не подходит: нужна механика", "Wrong tool: the target needs mechanic"), profile["kind"])
        print(tr("Подходящий инструмент: market buy", "Matching tool: market buy"), profile["market"])
        exit(1)
    if profile["service"] != "lab_control" or not profile["version"].startswith("1."):
        print(tr("Camera Payload подходит только к lab_control версии 1.x.", "Camera Payload only works against lab_control version 1.x."))
        exit(1)
    selector = profile["id"]
    layout = profile["layout"]
    payload = {"fingerprint": profile["fingerprint"]}
    pad = "A" * (layout["frame_words"] * layout["word_size"])
    entry_address = layout["code_base"] + layout["entry_offset"]
    payload["buffer"] = pad + "|" + str(entry_address) + "|" + layout["canary"]
    check = net.probe(address, selector, payload)
    print(check["feedback"])
    if not check["ok"]:
        exit(1)
    if profile["local"]:
        result = net.privesc(payload, selector)
    else:
        result = net.exploit(address, selector, payload)
    print(result)
    if not result["ok"]:
        exit(1)
except as error:
    print(tr("Эксплоит не выполнен:", "Exploit failed:"), error)
    exit(1)
```

## main.adr

```python
# Собственный тип устройства, служба и уязвимости типа и отдельного экземпляра.
# A custom device type, its service, and vulnerabilities of the type and of a single instance.

# Строка на языке игры. / A string in the game language.
def tr(ru, en):
    if plugin.lang() == "en":
        return en
    return ru

def load(event):
    world = plugin.world()
    template = plugin.template("camera")
    template["kind"] = "camera"
    template["org"] = null
    template["router"] = null
    template["domain"] = null
    template["lan_ip"] = null
    template["os"] = "LabOS 1.0"
    template["logs"] = []
    template["mail"] = []
    template["custom_vulns"] = []
    template["services"] = [{"port": 9080, "name": "lab_control", "version": "1.0", "running": true, "banner": "Lab Camera Control", "pages": []}]
    kind = plugin.device_type("smart_camera", template)
    plugin.vulnerability("camera_access", {"device_type": kind, "service": "lab_control", "version_prefix": "1.", "access": "shell", "exploit": {"kind": "overflow", "difficulty": 3, "hint": tr("Камера хранит адрес служебного обработчика рядом с кадром запроса.", "The camera keeps the address of its service handler right next to the request frame."), "market": "device_lab:camera_exploit"}})
    plugin.vulnerability("camera_kernel", {"device_type": kind, "local": true, "version_prefix": "LabOS 1.", "access": "root", "exploit": {"kind": "race", "difficulty": 2, "hint": tr("Подмени ресурс после проверки, до его использования.", "Swap the resource after the check, before it is used.")}})

    plugin.catalog("market", "camera_exploit", {"name": "Camera Payload", "price": 180, "desc": tr("Эксплоит переполнения камер LabOS. Исходник можно редактировать.", "Overflow exploit for LabOS cameras. The source is editable."), "file": "camera_payload.adr", "code": plugin.asset("camera_payload.adr")})

def create(event):
    world = plugin.world()
    n = plugin.get("created", 0) + 1
    ip = f"198.18.{n // 250}.{n % 250 + 1}"
    host = f"lab-camera-{n}"
    mid = plugin.spawn("device_lab:smart_camera", {"hostname": host, "ip": ip, "up": true})
    plugin.user(mid, "operator", "lab123", false)
    plugin.write(mid, "/etc/lab/device.txt", tr(f"Камера {n}: тестовое устройство SDK", f"Camera {n}: SDK test device"))
    plugin.vulnerability(f"single_device_{n}", {"machine": mid, "service": "lab_control", "version_prefix": "1.0", "access": "info"})
    # Узел сразу появляется на игровой карте. / The host shows up on the network map right away.
    world = plugin.world()
    world["player"]["known_machines"].append(mid)
    plugin.apply({"player": world["player"]})
    plugin.set("created", n)
    print(tr(f"Создано устройство {host}: {ip}, id={mid}", f"Device created {host}: {ip}, id={mid}"))
    print(tr(f"probe {ip} — удалённые уязвимости типа и экземпляра; локальную исследуй после входа", f"probe {ip} — remote vulnerabilities of the type and the instance; research the local one after you log in"))
    print(tr(f"research -h 3 {ip} device_lab:camera_access — подсказки и параметры", f"research -h 3 {ip} device_lab:camera_access — hints and parameters"))
    print(tr(f"exploit new ~/scripts/camera.adr {ip} device_lab:camera_access — свой код", f"exploit new ~/scripts/camera.adr {ip} device_lab:camera_access — your own code"))
    print(tr("Готовый: market buy device_lab:camera_exploit; затем exploit -f ~/scripts/camera_payload.adr -s device_lab:camera_access ", "Ready-made: market buy device_lab:camera_exploit; then exploit -f ~/scripts/camera_payload.adr -s device_lab:camera_access ") + ip)
    print(tr("После входа исследуй device_lab:camera_kernel для локального эксплоита", "After logging in, research device_lab:camera_kernel for a local exploit"))

def tick(event):
    plugin.set("ticks", plugin.get("ticks", 0) + 1)

def info(event):
    print(tr("Создано устройств:", "Devices created:"), plugin.get("created", 0))
    print(tr("Тактов мира:", "World ticks:"), plugin.get("ticks", 0))
```

## plugin.json

```json
{
  "id": "device_lab",
  "name": "Лаборатория устройств",
  "name_en": "Device Lab",
  "version": "1.0.0",
  "api": 1,
  "entry": "main.adr",
  "permissions": [
    "content"
  ],
  "events": {
    "on_load": "load",
    "on_tick": "tick"
  },
  "commands": {
    "lab_create": "create",
    "lab_info": "info"
  },
  "assets": [
    "camera_payload.adr"
  ]
}
```
