### Receipt Manager

Summary
* Clone the repository
* Install all required dependencies
* Generate SSL certificates
* Run the receipt-parser-server

### Step 1: Clone the repository
First, clone the repository.

```
git clone https://github.com/ReceiptManager/receipt-parser-server
```

### Step 2: Install project dependencies
 Please notice that you install following packages with your favorite package manager:
* python
* python-pip
* libmagickwand-dev (*)

(*) please note that the name depend on your distribution. On arch it is called `libmagickwand`

After, install the python dependencies. You may run this as `root`.
```
cd Server
pip install -r requirements.txt
```

### Step 3: Generate SSL certificates
Now, generate new SSL certificates. First generate an new file called `.private_key` and
type your favorite password. Please submit at least `8` characters. You can do this using echo like:
```
echo "favorite_password" > .private_key
```

The password is used to generate the root certificate. Generate the `cert` files using
```
make generate_cert
```

Now, you should see new certificates located
in `cert` folder which is located in the root directory.

<p align="center">
<img src="https://i.imgur.com/fZsI0kY.png"></p>

### Step 4: Run the server
You can start the `receipt-server` using:
```
make serve
```

<p align="center">
  <img src="https://i.imgur.com/J81IIzV.png">
</p>

Now, the setup is complete. You can use the server using the [receipt-manager-app](https://github.com/ReceiptManager/receipt-manager-app).The  server API token is shown in the console. 

Now, go the the `receipt-manager-app` and change the app settings.