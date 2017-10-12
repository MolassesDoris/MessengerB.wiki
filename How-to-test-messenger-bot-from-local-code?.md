Currently this is the only way I've figured out how to do this.

1. Make a Facebook Page e.g. "Bot1"
2. Make a facebook app for this through the FB developer page
3. Download and install ngrok
4. In the messengerbot app package run app.py
5. When it runs it'll be on HOST:PORT
6. Run ngrok http PORT
7. It should look like this kinda.

ngrok by @inconshreveable                                      (Ctrl+C to quit)
                                                                               
Session Status                online                                           
Version                       2.2.8                                            
Region                        United States (us)                               
Web Interface                 http://127.0.0.1:4040                            
Forwarding                    http://07aada26.ngrok.io -> localhost:5000       
Forwarding                    **_https://07aada26.ngrok.io_** -> localhost:5000

8.Take the link that's bolded and italicized and go to facebook dev page and go to Products/Webhooks
9. Click on edit subscription
10. On the call back url put this url **_https://07aada26.ngrok.io_**
11. Put the verify token that you have in your handle_verification method in app.py
12. Verify and save