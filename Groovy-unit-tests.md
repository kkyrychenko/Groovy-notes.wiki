## Introduction
This article contains the experience gained in the process of Groovy scripts development.
Due to the specifics of the project the only libraries for testing our team could use were JUnit + Mockito. Here you can find different ways of mocking in Groovy scripts tests which can help you to write effective unit tests. All 3 methods can be combined in one test if it is necessary.
 
## Mockito
This way of mocking can be used if you have any third party classes in your **lepContext**.
It should be mentioned that using Mockito in Groovy is not much different from using in Java and you can use all your previous experience with Mockito. All the third party classes can be mocked with **@Mock** annotation as in JAVA. E.g.:

<br>`@Mock`
<br>`private AddressService addressService`

After providing this mock with the appropriate way to your test lepContext it can be used like in JAVA:
<br>`when(addressService.findOne(any())).thenReturn...`
<br>...
<br>`verify(addressService).save(any())`

## Expando Meta-Class (EMC)
This method can be used for mocking objects which are initialized in the tested class and are not able to be tested with Mockito. For example the field of the class:
<br>`RestTemplate restTemplate = new RestTemplate()`
<br> is unable to be mocked with Mocktito. 
<br>In this case we 
<br>See: https://groovy-lang.org/testing.html#testing_guide_emc
# TBD
## MOCKFOR

order matters