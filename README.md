# 2a_Stop_and_Wait_Protocol
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
Client
```
import socket
c = socket.socket()
c.connect(("localhost", 8000))
c.settimeout(5)
print("Connected to server...")
while True:
    msg = input("Message: ")
    while True:
        c.send(msg.encode())

        if msg == "exit":
            break

        try:
            ack = c.recv(1024).decode()

            if ack == "ACK":
                print("ACK received")
                break   # Send next frame

        except socket.timeout:
            print("No ACK received, Resending...")

    if msg == "exit":
        break
c.close()
```
Server
```
import socket
s = socket.socket()
s.bind(("localhost", 8000))
s.listen(1)
print("Server ready... Waiting for connection")
c, addr = s.accept()
print("Connected to", addr)
while True:
    msg = c.recv(1024).decode()

    if not msg:
        break

    print("Received:", msg)

    # Send ACK for every received frame
    c.send("ACK".encode())

    if msg == "exit":
        break

c.close()
s.close()
```
## OUTPUT
<img width="1067" height="254" alt="image" src="https://github.com/user-attachments/assets/76487d43-fcf5-4c86-9e0e-faa02e8ea0b7" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
