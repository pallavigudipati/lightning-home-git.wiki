# Welcome to the HP Home wiki!

This wiki contains all the thoughts and links to projects that I went through before/to put this together. 

## Hardware

This project uses Philips Hue products. I bought a Philips Bridge (which controls all the Hue products) and a Philips LightStrip 2. The products come with pretty detailed set-up guides. After setting up, I used their Philips Hue iOS App to make sure everything works and to get the IP Adress etc. Once you know the IP address of the bridge, you can also use a simpe webapp they have to experiment with the commands to get the desired results.

## ASR

There were a lot of options here, but I wanted to complete this project with zero expenditure on software and to be able to mess with the language model to add my own 'spells'. My initial idea was to get this running on Heroku or similar hosting websites and then use API calls from my app. Google Voice API is awesome but the service gets billed after 60 days. It also had restrictions over usage and it's pretty much out of my hand. Kaldi was another good service with some active research going on. However it was insanely complicated to setup on a server. CMU Sphinx was my next option and the whole thing comes packaged in a jar so is super easy to deploy. CMU Sphinx also has another sub-project called pocketsphinx which I ended up using as it can link directly to your android app and saves the time taken to stream the audio to a server. Do note that this application is limited to very few spells, thus pocketsphinx is good enough for it. To customize the language model, I removed the whole dictionary (to avoid confusion) and added the few words I wanted to use (I used the arpabet pronunciation syntax). Next, I added few basic grammar rules to build up multi-word spells.

## Lights



## App