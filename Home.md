# Releasenotes
## Version 1.0.3 - 1.0.6
* Bugfixes, see commit-comments please
## Version 1.0.2
* Testclass-generator: Generates the correct initial values for datatype long (0L) and float (0f)
* Testclass-generator: The null value for the deencapsulation-call (for not public methods) was wrong for complex types. There must be used the type-class, see the first parameter "String.class" in the object-array: 

`		param1 = null;`
		`Deencapsulation.invoke(testSubject, "doSmth", new Object[] {`
				`String.class, param2 });`