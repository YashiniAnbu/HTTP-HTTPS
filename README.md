# HTTP and HTTPS

## What is HTTP?

HTTP stands for **Hypertext Transfer Protocol**. HTTP is essentially a set of rules that defines how messages are formatted and transmitted between web browsers (like Chrome or Safari) and web servers. When you type a URL into your browser or click a link, your browser sends an HTTP request to a server, which then sends back an HTTP response containing the webpage, image, or other resource you requested.

### HTTP Example

http://example.com/

---

## What is HTTPS?

HTTPS stands for **Hypertext Transfer Protocol Secure**. It is the secure version of HTTP that encrypts all data transmitted between your browser and the website’s server. This means that even if someone intercepts the data traveling between you and the website, they cannot read it because it is encrypted.

### HTTPS Example

https://www.google.com/

---

## Common HTTP Methods

- GET (retrieve data)  
- POST (submit data)  
- PUT (update data)  
- DELETE (remove data)  

---

## Key Differences Between HTTP and HTTPS

### HTTP:
- Sends data without protection  
- Anyone can read the information  
- Hackers can easily steal data  
- Modern browsers warn that these sites are not secure  

### HTTPS:
- Scrambles all data being sent  
- Stops hackers from reading information  
- Confirms the website is real and trustworthy  
- Shows a padlock icon in the browser  

---

## How HTTP Works?

HTTP is an application layer protocol in the OSI network communication model. It defines several types of requests and responses to facilitate communication.

When you want to view data from a website, your browser sends an HTTP **GET** request.  
If you are submitting information, such as a contact form or a new comment, you send an HTTP **POST** request.  
If you need to update information that is already on the server, you would use an HTTP **PUT** request.

Similarly, the server sends different types of HTTP responses in the form of status codes:

- **200 OK**: The request was successful  
- **400 Bad Request**: The server could not understand the request  
- **404 Not Found**: The requested resource does not exist  

---

## How HTTPS Works?

HTTPS adds encryption to regular HTTP to keep data safe.

### The Setup

HTTPS websites get a special digital certificate from a trusted authority. This certificate proves the website is legitimate and contains encryption tools.

### The Connection Process

1. You visit an HTTPS website  
2. Your browser asks for the website’s certificate to verify it is real  
3. The website sends its certificate with a public key  
4. Your browser checks the certificate. If valid, it uses the public key to encrypt a secret session key and sends it to the website  
5. The website decrypts the message using its private key, retrieves the session key, and confirms receipt  
6. Both browser and website now use the same session key to encrypt all data exchanged during your visit  

---

## Connect with Me

- LinkedIn: [YASHINI A](https://www.linkedin.com/in/yashinia/)
