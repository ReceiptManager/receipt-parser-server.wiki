### Install using pip

First, clone the repository.

```
git clone https://github.com/ReceiptManager/receipt-parser-server
```

After go in the server directory and install the required dependencies
```
cd Server
pip install -r requirements.txt
```

If you have not pip installed. Use your favorite package manager to install `python` and `python-pip`.
Now, generate new ssl certficates. First generate an new file called `.private_key` and
type your favorite password. Please submit at least `8` characters.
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

If you want to execute the server. Run
```
make serve
```

### Verifiy
If you do all steps correctly. The server is running at `https://[YOUR-IP]:8721`.

<p align="center">
  <img src="https://i.imgur.com/xcwvmYa.png">
</p>