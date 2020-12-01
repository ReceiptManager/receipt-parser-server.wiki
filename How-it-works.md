## How it works

<p align="center">
<img src="https://miro.medium.com/max/647/1*KVZia8odiR2W-b6TOySjsg.png">
</p>

#### Client

1. At first the user takes an photo of the receipt.
2. The photo is uploaded to your server via a POST request

Now, the photo is stored at the server.

#### Server

1. Server increase the contrast of the given image
2. Blur is applied to the image
3. The server uses pytesseract to parses the text

Now, the parsed text is send as a JSON response

#### Client

1. The application convert the JSON response to a receipt object
2. The application auto fill the text-fields
