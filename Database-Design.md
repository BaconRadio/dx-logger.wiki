DX-Logger uses a MongoDB database, designed in a way to allow reading without the need to parse JavaScript objects. The exception to this rule are the fields `radio_bands` and `antenna_bands`, these are arrays containing the bands available to the radio/antenna described. An Entity relationship diagram for the database can be downloaded bellow.
![image](https://user-images.githubusercontent.com/29355368/229776568-28424c1f-0b53-43a5-8e49-332dfb47e1e3.png)

[Download ERD as a PDF](https://github.com/BaconRadio/dx-logger/files/11147860/ERD.pdf)
