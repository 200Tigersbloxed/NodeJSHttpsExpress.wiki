# How do I edit the Port?
## As of v1.0.2
### Editing HTTP Port
1) Open Configuration.json
2) Find httpPORT
3) Change the number to the port you want (80 is recommended for HTTP)
### Editing HTTPS Port
1) Open Configuration.json
2) Find httpsPORT
3) Change the number to the port you want (443 is recommended for HTTPS) 
## As of v1.0.0
Easy
1) Edit the server.js file with whatever editor you use. (Preferred: Visual Studio Code)
2) Change the port var to whatever port number you want. (Example: 80 for main HTTP connections)
3) Run the batch file or run the file in terminal (for Linux and macOS)
4) Visit http://localhost:80 in your web browser (On the local machine use localhost)
5) Done!