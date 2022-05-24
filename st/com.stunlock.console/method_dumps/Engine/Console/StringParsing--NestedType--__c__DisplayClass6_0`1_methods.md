Type: <>c__DisplayClass6_0`1


	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/<>c__DisplayClass6_0`1
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.StringParsing/<>c__DisplayClass6_0`1
	System.Boolean <RegisterParseableDecimalType>b__0(System.String s, System.Object& value)
		ulong local3 = 0
		value. = constant5

		if (s != 0)
		    Engine.Console.StringParsing/TryParseNumberDelegate`1<T> tryParseDelegate = this.tryParseDelegate

		    System.String string = s.Replace(",", ".") //(String oldValue, String newValue)
		    System.Globalization.NumberStyles style = this.style
		    ulong local8 = 0

		    System.Globalization.NumberFormatInfo invariantInfo = System.Globalization.NumberFormatInfo.InvariantInfo
		    System.Int32 local10 = style.value__

		    System.Boolean boolean = tryParseDelegate.Invoke()
		    value. = boolean
		else
		    ulong local14 = 0
		endif
        
		return local14
		throw new System.NullReferenceException()


