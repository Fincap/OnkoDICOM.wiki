## 1 Data Element
> Note: This document heavily references the [DICOM Standard](https://www.dicomstandard.org/current/) maintained and published by NEMA.

### 1.1 Tags
A DICOM file consists of a sequence of Data Elements (the Data Set) which describe instances of real world information. Data Elements are uniquely identified by a tag consisting of two parts: the Group Number and the Element Number. Although similar or related Data Elements often have the same Group Number; a Data Group does not convey any semantic meaning. _Some_ Data Elements may occur more than once in a DICOM's Data Set. A tag is represented by two 16-bit unsigned integers representing the Group Number followed by Element Number, for example the Data Element _Modality_ is represented by the tag _(0008,0060)_.

### 1.2 Value Representation
Each Data Element has a Value Representation (VR) which describes the data type and format of the Data Element's values. A VR determines the length of the Data Element's value and which characters are permitted in the value. VRs are encoded with two uppercase letters from the DICOM default character set (i.e. A - Z). A list of all VRs and their specifications can be found in the [DICOM Standard PS3.5 Section 6.2](http://dicom.nema.org/medical/dicom/current/output/chtml/part05/sect_6.2.html).

### 1.3 Transfer Syntax
Every DICOM file has a Transfer Syntax which communicates how the subsequent data is encoded. The default Transfer Syntax provided by the Standard is _DICOM Implicit VR Little Endian Transfer Syntax_.

The first attribute of this Transfer Syntax is Implicit VR, which means that in each Data Element outside the _File Meta Information header_ (more on this later), it is not necessary to declare the VR as every tag already has an implicit VR defined in the Standard. In an Explicit Transfer Syntax, each Data Element's VR would have to be declared within each Data Element.

The second attribute of the Transfer Syntax is Little Endian. Endianness describes the order in which bytes are interpreted. [DICOM Standard PS3.5 Section 7.3](http://dicom.nema.org/medical/dicom/current/output/chtml/part05/sect_7.3.html) defines Little Endian Byte Ordering as follows:
* In a binary number consisting of multiple bytes (e.g., a 32-bit unsigned integer value, the Group Number, the Element Number, etc.), the least significant byte shall be encoded first; with the remaining bytes encoded in increasing order of significance.
* In a character string consisting of multiple 8-bit single byte codes, the characters will be encoded in the order of occurrence in the string (left to right).

Using a Data Element Tag for _Modality_ as an example, we can see an example of how Little Endian Byte Ordering works. Consider the bytes represented in hexadecimal:

`08 00 60 00`

Let's say we already know that these four bytes represent the tag. We also know (as was established above in 1.1) that the Data Element's tag consists of two 16-bit unsigned integers. We also know from our knowledge of mathematics that a pair of hexadecimal numbers represent a byte (8 bits). From these points we can deduce that the above represents 4 bytes, which means there are two 16-bit numbers present: `08 00` and `60 00`. Little Endian Byte Ordering dictates that these bytes were encoded with the least significant byte first. Essentially this means we are reading each of these bytes right to left. This results in the bytes being interpreted as `0x0008` and `0x0060`. This quite clearly corresponds to the Group Number and Element Number (0008, 0060), which represents the DICOM's _Modality_.

Big Endian is also defined in the DICOM Standard, however the only Big Endian Transfer Syntax defined has been retired by the Standard.

### 1.4 File Meta Information

**To write...**