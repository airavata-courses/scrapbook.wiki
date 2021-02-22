This service allows you to upload a file (via POST), and will store the (normally hidden) metadata that is embedded in that file to MongoDB. The service focuses on displaying the metadata from Exif images (i.e. .jpeg files).

Dependencies

   * Python
   * Flask
   * [Exif metadata extractor](https://github.com/ianare/exif-py)

Post: 12000

How to run

```bash
cd scrapbook-gateway-service

python3 -m env env # creating a virtual environment

source env/bin/activate

pip install -r requirements.txt

python app.py
```