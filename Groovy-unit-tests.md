## INTRODUCTION
This article contains the experience gained in the process of Groovy scripts development.
Due to the specifics of the project the only libraries for testing our team could use were JUnit + Mockito. Here you can find different ways of mocking in Groovy scripts tests which can help you to write effective unit tests. All 3 methods can be combined in one test if it is necessary.
 
# TBD
## MOCKITO
First of all it should be mentioned that using Mockito in Groovy is not much different from using in Java. All the third party classes can be mocked with @Mock annotation as in JAVA. E.g.:

`@Mock`

`private AddressService addressService`

## METACLASS
See: https://groovy-lang.org/testing.html#testing_guide_emc
## MOCKFOR

order matters