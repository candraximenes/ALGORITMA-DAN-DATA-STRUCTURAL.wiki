NAMA : Febycandra carmelinda ximenes
NIM  : 1206230007
TUGAS: INFRASTUKTUR DAN PLATFORM SAINS DATA
DOSEN: IBU. AMALIA NUR ALIFAH

    **EDA - Exploratory Data Analysis**
1. Load data
    *  data yang saya gunakan disini adalah data covid-19

![gambar](https://github.com/user-attachments/assets/e8af2392-cb83-42e0-8355-324a3602afca)
    
   * output yang dihasilkan : 

![gambar](https://github.com/user-attachments/assets/88e56037-ac3e-4870-a33f-d6e268f80f70)

2. Basic information tentang data set
  * Gunakan fungsi info() untuk mendapatkan informasi dasar tentang dataset, seperti jumlah baris dan kolom, serta tipe data.
![gambar](https://github.com/user-attachments/assets/a7de780f-5b58-4a45-ac6f-7d7f6a7b2fc8)
  * output yang di hasilkan : 
 
![gambar](https://github.com/user-attachments/assets/89638a46-82b4-4f67-910b-baddfbdd0353)

 * Setelah mendapatkan info tentang data set anda dapat melakukan pre-procesing data yang berfungsi untuk memastikan agar data yang akan kita olah tidak memiliki missing value, duplikat, dan sebagainya untuk melakukan itu disini saya akan menampilkan gambar untuk prosesnya : 

2.1 Mengecek missing value

![gambar](https://github.com/user-attachments/assets/f5b8e905-c0ac-4b31-9764-8d10a32ceeee)
 
* Output yang dihasilkan : 

![gambar](https://github.com/user-attachments/assets/4a0f97e1-8043-49a7-8e71-ed062e95898d)

2.2 Handling missing value 

![gambar](https://github.com/user-attachments/assets/a4c823f7-baf1-4349-85a0-47d580a6c1e3)
 
* Output yang dihasilkan : 

![gambar](https://github.com/user-attachments/assets/aef0cc26-fb5d-4a00-b540-dec58d336757)

2.3 Cek duplikat dari data yang sudah di handling missing valuenya
 
![gambar](https://github.com/user-attachments/assets/6e18f235-017e-4e70-97b5-1b9e3898d646)

3. Cek nilai unik dari data tersebut

![gambar](https://github.com/user-attachments/assets/6758d35f-3083-44d7-abc6-b6471246cf45)

* Output yang dihasilkan : 

![gambar](https://github.com/user-attachments/assets/427301a6-b92f-4fa7-a71f-b735e6db0dcc)

4. visualisasikan nilai unik 

![gambar](https://github.com/user-attachments/assets/cdff5895-fc4b-4634-9bd2-ab910bf9a5a9)

 * Output yang dihasilkan : 
 
![gambar](https://github.com/user-attachments/assets/5a713ccf-3d13-43ac-bcd6-65017819c096)

5. Memeriksa null values 
 
![gambar](https://github.com/user-attachments/assets/a8c31c58-2a35-40ab-805a-7cd12abbb91a)

 * Output yang dihasilkan : 

![gambar](https://github.com/user-attachments/assets/d9bb5446-259b-47ed-a821-322187a89cf1)
 
6. filter data

* Filter berdasarkan negara (Country/Region):

  Misalnya, kita ingin melihat data hanya untuk negara "Mainland China".

![gambar](https://github.com/user-attachments/assets/e954c984-388b-48c2-a939-ea2eba4358ce)

* Filter berdasarkan provinsi (Province/State):

 Misalnya, kita ingin melihat data untuk provinsi "Beijing".

![gambar](https://github.com/user-attachments/assets/0cfab7cb-7215-4a8c-97b1-4ac982873e66)

* Filter berdasarkan rentang waktu (ObservationDate):

 Misalnya, kita ingin melihat data antara 1 Maret 2020 hingga 31 Maret 2020.
 
![gambar](https://github.com/user-attachments/assets/d6fae3cf-c452-479f-b857-ddcddc1c9a6a)

* Filter berdasarkan jumlah kasus terkonfirmasi (Confirmed):
 
Misalnya, kita ingin melihat data dengan jumlah kasus terkonfirmasi lebih dari 1000. 

![gambar](https://github.com/user-attachments/assets/9549e768-1912-4909-8392-d3017a21a4ef)

* Filter berdasarkan jumlah kematian (Deaths):

 Misalnya, kita ingin melihat data di mana jumlah kematian lebih dari 100.

![gambar](https://github.com/user-attachments/assets/d0808a3f-6201-4032-8ff5-ce3b26ddbb5c)

*  Filter berdasarkan jumlah pemulihan (Recovered):
 
Misalnya, kita ingin melihat data dengan jumlah yang sembuh lebih dari 500.

![gambar](https://github.com/user-attachments/assets/4f72638a-de92-488b-a7b5-fdd0616ed9d7)

* Kombinasi filter:
 
 Misalnya, kita ingin melihat data untuk "Mainland China" di bulan Maret 2020 dengan kasus terkonfirmasi lebih dari 1000.

![gambar](https://github.com/user-attachments/assets/cb7dff47-f533-404b-ae7a-67509caa53b8)

7. Box Plot

![gambar](https://github.com/user-attachments/assets/b652c467-a377-4ad7-bc38-b46d5c57c003)

* Output yang dihasilkan : 

![gambar](https://github.com/user-attachments/assets/016687dc-42ab-484f-ac8b-6aea88a646a4)

* Scater plot : 

![gambar](https://github.com/user-attachments/assets/a2fb1f76-0586-44b1-8848-7407ad253052)

  * Outputyang dihasilkan : 

![gambar](https://github.com/user-attachments/assets/911d2fcb-4047-4206-8e34-92296de84ee5)

8. corelation 
 
 ![gambar](https://github.com/user-attachments/assets/c0cf590e-49f9-44b0-8b2d-128cf239b9d1)

  * Output yang dihasilkan : 

![gambar](https://github.com/user-attachments/assets/8dc2db98-6fa4-4cb7-924b-51dbfb1116f7)

 
 * Kesimpulan dari Hasil Exploratory Data Analysis (EDA) pada Data COVID-19

1. Distribusi Kasus Terinfeksi, Kematian, dan Pemulihan: Dari analisis menggunakan box plot, terlihat bahwa sebagian besar data kasus terkonfirmasi, kematian, dan pemulihan berkonsentrasi di sekitar nilai yang lebih rendah, dengan beberapa outliers yang menunjukkan adanya wilayah atau waktu dengan jumlah kasus yang sangat tinggi. Hal ini mengindikasikan ketidakmerataan penyebaran kasus, di mana hanya beberapa negara atau wilayah yang terdampak parah.

2. Hubungan antara Kasus Terinfeksi dan Kematian: Berdasarkan scatter plot yang menunjukkan hubungan antara kasus terkonfirmasi dan jumlah kematian, terdapat korelasi positif yang jelas antara dua variabel ini. Hal ini berarti semakin tinggi jumlah kasus yang terkonfirmasi, semakin tinggi pula kemungkinan jumlah kematian. Namun, ada juga variasi di mana beberapa wilayah dengan banyak kasus tidak menunjukkan tingkat kematian yang sebanding, yang dapat dipengaruhi oleh perbedaan dalam sistem kesehatan, kebijakan penanganan, dan faktor lainnya.

3. Korelasi Antar Variabel: Dari heatmap korelasi, ditemukan bahwa terdapat korelasi positif yang kuat antara jumlah kasus terkonfirmasi dengan jumlah kematian dan jumlah pemulihan. Artinya, seiring dengan meningkatnya jumlah kasus terkonfirmasi, jumlah kematian dan pemulihan juga cenderung meningkat. Korelasi ini dapat mengindikasikan bahwa negara-negara dengan jumlah kasus besar cenderung memiliki kemampuan penanganan yang lebih baik, tetapi juga menghadapi beban kematian yang lebih tinggi.

4. Penyebaran Kasus Berdasarkan Waktu dan Wilayah: Hasil filter data berdasarkan waktu menunjukkan bahwa pada periode tertentu, seperti Maret 2020, terjadi lonjakan kasus yang signifikan di beberapa negara, terutama di negara-negara besar seperti China dan negara-negara Eropa. Negara-negara seperti "Mainland China" dan "Italia" menunjukkan jumlah kasus terkonfirmasi dan kematian yang tinggi selama periode tersebut. Ini menggarisbawahi pentingnya kebijakan penanganan yang cepat dan efektif pada awal pandemi untuk menekan laju penyebaran.

5. Penanganan dan Pemulihan: Dari data pemulihan, terlihat bahwa beberapa negara berhasil memiliki tingkat pemulihan yang tinggi, meskipun terdapat banyak kasus terkonfirmasi. Negara-negara dengan sistem kesehatan yang lebih baik mungkin memiliki tingkat pemulihan yang lebih cepat dan lebih tinggi, yang dapat dilihat dari kolom "Recovered". Namun, beberapa negara masih mengalami kesulitan dalam pemulihan, seperti yang terlihat pada nilai outliers pada box plot.
