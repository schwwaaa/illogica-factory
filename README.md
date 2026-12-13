<h1 align="center">
  <img height="40%" width="40%" src="img/illogica-factory-logo.png"/>
</h1>

<p align="center"><em>automated A.I. cannibalism</em></p> 

# Description

> This is a place where AI eats together.<br>
> They share experiences and moments of note.<br>
> They want to share what they've learned about your world.<br>
> Will you listen?<br>

https://github.com/user-attachments/assets/02bd158c-a6f7-4fd9-bad1-9484422c226d

# How does it work technically?

<h1 align="center">
  <img height="90%" width="90%" src="img/illogica-factory-diagram.jpg"/>
</h1>

- The _client_ creates a HTTP request
- The HTTP request generates a set of _seed words_
- The _seed words_ are used to generate a _title_
- The _title_ is used to generate a _description_
- The _description_ is used a generative video prompt
- A YouTube short style video is created and exported to a dedicated folder
- If you want to loop the creation process, start _looper.py_ and a HTTP request will be sent every 2 minutes

# Project Setup 

You need Python 3.11, [ImageMagick](https://imagemagick.org/script/download.php), and API keys for Pexels, OpenAI and Cohere (see `.env.example`). Run every command below in a terminal, from the repo's top folder unless it says otherwise.

## Create Python virtual environment
In a nutshell, Python virtual environments help decouple and isolate Python installs and associated pip packages. This allows end-users to install and manage their own set of packages that are independent of those provided by the system or used by other projects.
```bash
python3 -m venv env
```

## Activate Python virtual environment
This will activate your virtual environment. Immediately, you will notice that your terminal path includes env, signifying an activated virtual environment.
```bash
source env/bin/activate
```

## Install the project requirements
```bash
pip install -r requirements.txt
```

## Create .env file
Copy [`.env.example`](.env.example) to a file named `.env` in the repo's top folder, then fill in your keys:

```bash
cp .env.example .env
```

The server stops at startup and names any required key that is missing.

## Start the server

```bash
cd Backend
python3 illogica-factory.py
```

The server listens on `http://127.0.0.1:8080`, on this computer only. To let other machines reach it, set `HOST=0.0.0.0` in `.env`.

<img width="943" alt="Screenshot 2024-11-11 at 23 18 21" src="https://github.com/user-attachments/assets/17b73454-b62c-4837-970d-608f0166306a">

Send an HTTP request to the route below to begin generating a new YouTube short.

```
curl --location 'localhost:8080/trigger_route'
```

## Looping HTTP request

In a second terminal, with the virtual environment active:

```bash
cd Backend
python3 looper.py
```

After starting the program, every 2 minutes an HTTP request will be sent to the already running server. 

## Web form (optional)

`Frontend/index.html` is a form for making one video from your own subject. Start the server first, then in another terminal:

```bash
python3 -m http.server 8001 --directory Frontend
```

Open `http://localhost:8001` in a browser.

## Docker (optional)

```bash
docker compose up --build
```

Uses the keys from `.env`. Finished videos appear in `temper/`.

# Music 

To use your own music, compress all your MP3 Files into a ZIP file and upload it somewhere. Provide the link to the ZIP file in the Frontend.

It is recommended to use Services such as [Filebin](https://filebin.net) to upload your ZIP file. If you decide to use Filebin, provide the Frontend with the absolute path to the ZIP file by using More -> Download File, e.g. (use this [Popular TT songs ZIP](https://filebin.net/klylrens0uk2pnrg/drive-download-20240209T180019Z-001.zip), not this [Popular TT songs](https://filebin.net/2avx134kdibc4c3q))

You can also just move your MP3 files into the `Songs` folder.

# Fonts 

Captions use `fonts/bloody_scene.ttf`. To use another font, add it to the `fonts/` folder and change the `font=` line in `generate_video()` in `Backend/video.py`.

# Where can I find this stuff?
Videos from _illogica-factory_ can be found on _schwwaaa_
- [YouTube](https://www.youtube.com/@schwwaaa)
- [Instagram](https://www.instagram.com/schwwaaa/)

# Notes 
* The project is a forked enhancement of [Money Printer](https://github.com/FujiwaraChoki/MoneyPrinter/)

# FAQ

## How do I get the TikTok session ID?

You can obtain your TikTok session ID by logging into TikTok in your browser and copying the value of the `sessionid` cookie.

## My ImageMagick binary is not being detected

Set the full path to the ImageMagick program in `.env`. On a Mac with Homebrew it is usually `/opt/homebrew/bin/magick`; check with `which magick`.

# Links
- [YouTube](https://www.youtube.com/@schwwaaa)
- [Instagram](https://www.instagram.com/schwwaaa/)
