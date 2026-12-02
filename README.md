# 2c.SIMULATING ARP /RARP PROTOCOLS
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
P
## PROGRAM - ARP
developed by : Syed Najmuddin M R
register no: 212225040456
# server.py
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("Server waiting for connection...")

c, addr = s.accept()
print("Client connected:", addr)

arp = {
    "192.168.1.1": "AA:BB:CC:DD:EE:01",
    "192.168.1.2": "AA:BB:CC:DD:EE:02",
    "192.168.1.3": "AA:BB:CC:DD:EE:03"
}

ip = c.recv(1024).decode()
print("Received IP:", ip)

mac = arp.get(ip, "MAC address not found")
c.send(mac.encode())

c.close()
s.close()
```
# client.py
```
import socket

s = socket.socket()
s.connect(("localhost", 8000))

ip = input("Enter your IP address: ")

s.send(ip.encode())

mac = s.recv(1024).decode()

print("Received MAC address:", mac)

s.close()
```
## OUPUT - ARP
<img width="1917" height="1072" alt="image" src="https://github.com/user-attachments/assets/a1b72a0e-37bf-4a13-b833-f5f233b93210" />

## PROGRAM - RARP
# server.py
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("Server waiting for connection...")

c, addr = s.accept()
print("Client connected:", addr)

rarp = {
    "AA:BB:CC:DD:EE:01": "192.168.1.1",
    "AA:BB:CC:DD:EE:02": "192.168.1.2",
    "AA:BB:CC:DD:EE:03": "192.168.1.3"
}

mac = c.recv(1024).decode()

print("Received MAC:", mac)

ip = rarp.get(mac, "IP address not found")

c.send(ip.encode())

c.close()
s.close()
```
# client.py
```

import socket

s = socket.socket()

s.connect(("localhost", 8000))

mac = input("Enter your MAC address: ")

s.send(mac.encode())

ip = s.recv(1024).decode()

print("Received IP address:", ip)

s.close()
```
## OUPUT -RARP
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/24d4bcc2-abcd-4655-9fd7-9d4c70c7ec95" />

## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
