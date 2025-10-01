# Model Klasifikasi Buah

Model ini digunakan untuk mengklasifikasikan gambar buah ke dalam beberapa kategori, seperti Apple, Banana, Grape, Mango, dan Strawberry.


## Format Model
Model ini terdapat dalam beberapa format yang dapat digunakan untuk berbagai platform:

1. SavedModel
   untuk digunakan dalam berbagai aplikasi dan platform.  
   Path: 'saved_model/'

2. TensorFlow Lite 
   untuk digunakan di perangkat mobile dan edge.  
   Path: 'tflite/'
   - model.tflite: Model TensorFlow Lite
   - label.txt: File label (daftar kelas buah)

3. TensorFlow.js
   Format yang dapat dijalankan di browser menggunakan TensorFlow.js.  
   Path: 'tfjs_model/'
   - model.json: Arsitektur model dalam format JSON
   - group1-shard1of2.bin, group1-shard2of2.bin: Bagian-bagian model yang dibagi menjadi beberapa file.

