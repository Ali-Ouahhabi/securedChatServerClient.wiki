Instant messaging system Architecture	1
Server	1
Client	1
Client server Authentication	2
Client request to communicate with another user	2
The asked questions	3
Does the system protect against the use of weak passwords?	3
The resistance to denial of service attack	4
To what level does the system provide end-points hiding, or perfect forward secrecy?	4
end-points hiding	4
forward secrecy	4
If the users do not trust the server:	4
Code source link	4

# Instant messaging system Architecture
The architecture is based on a client server system for authentication and a client to client communication
## Server
With a  private and public keys
The server maintain a database  mapping usernames and hashed passwords 
The server permit to a user to sign up and authentify himself 
The server inform each connected client by any new connected or disconnected user and also a list of all connected client 
The server generate a symmetric key when a user want to communicate with another user, and communicate it to both users
## Client
 With the server public key
Client server Authentication
     ![Authentication and connexion anoucement](https://github.com/Ali-Ouahhabi/securedChatServerClient/blob/master/Ali%20Ouahhabi%20Problem%20set%203.svg)
* First Step: the client enter his username and password, the application will hash the password, and generate a symmetric key K, then send to the server Pubk[K]:K{USERNAME:Hash(Password)}

* Second Step: the server receive a new connection followed with the message Pubk[K]:K{USERNAME:Hash(Password)} with the server private key decrypt Pubk[K], then decrypted K{USERNAME:Hash(Password)}, check if the credential are in the database if it is the case send K{‘True’} otherwise send K{‘False’}
* Third step: user receive K{(‘False’|’True’)} decrypt the message if False ask the user to reenter the username and password and resend the authentication message to the server; otherwise if it is True it send back to the server the address of the Datagram Socket for peer client message 
## Client request to communicate with another user
![peer key generation](https://github.com/Ali-Ouahhabi/securedChatServerClient/blob/master/Ali%20Ouahhabi%20Problem%20set%203%20(1).svg)

when a user Y for the first time after his authentication, want to send a message to another connected user X, it firstly send a request to the server, for the address and a symmetric key to exchange secretly with X
At the reception of this request by the server, it generate a key and send it back to both users X and Y, X will Know that he will be expecting a message from Y and therefore he has the key Kxy to decrypt the received message from Y and also to encrypt messages for Y

