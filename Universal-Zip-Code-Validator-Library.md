Welcome to the Shr.UniversalZipCodeValidator wiki!


Universal Zip Code Validator Library

Technical Design Document

 
Contents

1.	Introduction	3
2.	Technical Design & Benefits	3
3.	Sequence Diagram	4
4.	UML Class Diagram	5
5.	Usage Scenarios	6
6.	Appendix	7

 
1.	Introduction

The validation of the country zip codes from user interfaces is a common problem scenario for multiple applications. Since Enterprise Commerce applications have global audience from most of the countries where Microsoft does business, there is a need to have a common place which applications can rely on for zip validations and not replicate this logic all over.

2.	Technical Design & Benefits

Considering the common need for validation of different user inputs, we have designed this library that can be easily extended and modified.
The Universal Zip Code validator components is loosely coupled with two interfaces – 
(a)	IValidatorFactory<T, C>
This interface helps define a very generic factory design pattern internally to get a validator suited for the request. 
(b)	IValidatorStrategy<T, I>
Another generic interface that help alienate actual validation strategy from the caller. We can have any number of different validation strategies and plug them in the validators that will be returned by the IValidatorFactory.

Additional benefits include:

* Ready for 158 countries zip code validations.
* For each of the country validators, they only specify the pattern they adhere to.
* All validation code is only at one place – the validation strategy. No redundancy.
* Validators can specify one or more patterns and can be configured as a rule either to match any or match all – each validator gets to define its own rules.
* Adding a new validator is as easy as adding a validation pattern to the least.
* Maintainable – as it adheres to Single-Responsibility principle.
* Testable – as it is highly decoupled with dependencies injected via interfaces.
* Reliable – as it confirms to Open-Closed principle.

This flexibility in design also paves way for any kind of entity validations to be easily plugged in to this component in future releases!

 
3.	Sequence Diagram
Please find the sequence diagram depicting object interactions when client requests validation of a US zip code. In case of any other country zip validations, the instance of zip code validator class will differ.
 
The client application only sees the UniversalZipCodeValidator class which has a static method called Validate. All further object interactions are internal to the library and are not exposed to the outside world.
 
4.	UML Class Diagram
Below is the detailed class diagram describing the component internal interfaces and classes and their relationships.
 
 
5.	Usage Scenarios

This library can be embedded as a Nuget package and can be placed on EC Feed so that all applications can take benefit of it.
If need be it can be further enhanced for country zip validation updates or introducing additional validators for generic use.

6.	Appendix

a)	Source of the zip code validation for countries:
http://unicode.org/cldr/trac/browser/tags/release-26-0-1/common/supplemental/postalCodeData.xml?rev=11071
