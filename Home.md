# geometa – Facilities to write and read OGC/ISO 19115/19139 geographic metadata in R


Facilities for write and read ISO/OGC geographic metadata

* R object-oriented model for OGC/ISO 19115/19139 geographic metadata
* Capacity to **write** ISO 19139 geographic metadata (XML format _encoding_)
* Capacity to **read** ISO 19139 geographic metadata (XML format _decoding_)

***

If you wish to sponsor geometa, do not hesitate to [contact me](mailto:emmanuel.blondel1@gmail.com) 

***

**Table of contents**

[**1. Overview**](#package_overview)<br/>
[**2. Package status**](#package_status)<br/>
[**3. Credits**](#package_credits)<br/>
[**4. User guide**](#user_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.1 Installation](#install_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.2 Metadata encoding](#encoding)<br/>
&nbsp;&nbsp;&nbsp;[4.3 Metadata decoding](#decoding)<br/>
[**5. API Documentation**](#package_api)<br/>
[**6. Issue reporting**](#package_issues)<br/>

<a name="package_overview"/>

### 1. Overview and vision
***

Until now, equivalent tools were existing for other programming languages (e.g. Java, Python) but not in R. [geometa](https://github.com/eblondel/geometa) intends to provide facilities to write and read OGC/ISO 19115/19139 geographic metadata in R, the latter metadata that can then be published in catalogues such as Geonetwork (e.g. with package [geonapi](https://github.eblondel/geonapi))

<a name="package_status"/>

### 2. Development status
***

TBD

<a name="package_credits"/>

### 3. Credits
***

(c) 2017, Emmanuel Blondel

Package distributed under MIT license.

If you use ``geometa``, i would be very grateful if you can add a citation in your published work. By citing ``geometa``, beyond acknowledging the work, you contribute to make it more visible and guarantee its growing and sustainability. You can get the preferred citation by running ```citation("geometa)``` in R.

<a name="user_guide"/>

### 4. User guide
***

<a name="install_guide"/>

#### 4.1 How to install geometa in R

For now, the package can be installed from Github
```R
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github to install ``geometa``. By default, package will be installed from ``master`` which is the current version in development (likely to be unstable). 

```R
require("devtools")
install_github("eblondel/geometa")
```

<a name="encoding"/>

#### 4.2 Metadata encoding

TBD

<a name="decoding"/>

#### 4.3 Metadata decoding

TBD

<a name="package_api"/>

### 5. API documentation
***

TBD

<a name="package_issues"/>

### 6. Issue reporting
***

Issues can be reported at https://github.com/eblondel/geometa/issues


