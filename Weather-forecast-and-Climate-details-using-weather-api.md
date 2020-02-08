                               ASE LAB EXPERIMENT -2
**Weather forecast**

The present weather details and the future details are also displayed based on the apis from the urls provided below
Weather details at that time:

https://api.openweathermap.org/data/2.5/"weather?"+"q="+ Details.CountryName + "&APPID=" + this.APIkey

weather details based on hourly forecast:

https://api.openweathermap.org/data/2.5/"forecast?"+"q="+ Details.CountryName +  "&APPID=" + this.APIkey


For this one weather component is created to give the inputs of the city name and code
 ![](https://github.com/RoshiniVarada/ASE_LAB_EXERCISES/blob/master/Tutorial2/pics/pic21.png)


After clicking the submit button


This gives the details from the weather api.
  ![](https://github.com/RoshiniVarada/ASE_LAB_EXERCISES/blob/master/Tutorial2/pics/pic22.png)



The hourly forecast temperatures are compared using canvas graphs from canvas.min.js
  ![](https://github.com/RoshiniVarada/ASE_LAB_EXERCISES/blob/master/Tutorial2/pics/pic23.png)
Using the canvas container the details are displayed by taking temp on y axis and dates on xaxis
  ![](https://github.com/RoshiniVarada/ASE_LAB_EXERCISES/blob/master/Tutorial2/pics/pic24.png)



The other hourly forecast details are displayed in the form of a carousel using ng carousel which is displayed in the form of a slide show
  ![](https://github.com/RoshiniVarada/ASE_LAB_EXERCISES/blob/master/Tutorial2/pics/pic25.png)

The entire page is designed responsively in bootstrap so that it can be used both for mobiles as well as desktops.
 
 ![](https://github.com/RoshiniVarada/ASE_LAB_EXERCISES/blob/master/Tutorial2/pics/pic26.png)
 ![](https://github.com/RoshiniVarada/ASE_LAB_EXERCISES/blob/master/Tutorial2/pics/pic27.png)
  ![](https://github.com/RoshiniVarada/ASE_LAB_EXERCISES/blob/master/Tutorial2/pics/pic28.png)
