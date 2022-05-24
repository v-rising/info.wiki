Type: StunConsoleColor


	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.StunConsoleColor
	System.Void .ctor(System.Char colorIdentifier, System.Byte r, System.Byte g, System.Byte b, System.Byte a)
		this.B = 0
		this.A = 0
		this.ColorIdentifier = colorIdentifier
		this.R = r
		this.G = g

		System.String string = System.String.Format()
		System.Byte byte = this.G

		System.String string2 = System.String.Format("{0:X}", string) //(String format, Object arg0)
		System.Byte byte2 = this.B

		System.String string3 = System.String.Format("{0:X}", string2) //(String format, Object arg0)
		System.Byte byte3 = this.A

		System.String string4 = System.String.Format("{0:X}", string3) //(String format, Object arg0)

		System.String string5 = System.String.Concat(string, string2, string3, string4) //(String str0, String str1, String str2, String str3)
		this.HexColorRGBA = string5
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.StunConsoleColor
	System.Void .ctor(System.Char colorIdentifier, System.String hexColorRGBA)

		if (hexColorRGBA.m_stringLength == 8)
		    ulong local4 = 0
		    System.Int32 2 = 2

		    System.String string = hexColorRGBA.Substring(local4, 2) //(Int32 startIndex, Int32 length)

		    System.String string2 = hexColorRGBA.Substring(2, 2) //(Int32 startIndex, Int32 length)
		    System.Int32 4 = 4
		    System.Int32 2 = 2

		    System.String string3 = hexColorRGBA.Substring(4, 2) //(Int32 startIndex, Int32 length)
		    System.Int32 6 = 6
		    System.Int32 2 = 2

		    System.String string4 = hexColorRGBA.Substring(6, 2) //(Int32 startIndex, Int32 length)
		    this.ColorIdentifier = 0
		    System.Int32 16 = 16

		    System.Byte byte = System.Convert.ToByte(string, 16) //(String value, Int32 fromBase)
		    this.R = byte
		    System.Int32 16 = 16

		    System.Byte byte2 = System.Convert.ToByte(string2, 16) //(String value, Int32 fromBase)
		    this.G = byte2
		    System.Int32 16 = 16

		    System.Byte byte3 = System.Convert.ToByte(string3, 16) //(String value, Int32 fromBase)
		    this.B = byte3
		    System.Int32 16 = 16

		    System.Byte byte4 = System.Convert.ToByte(string4, 16) //(String value, Int32 fromBase)
		    this.HexColorRGBA = hexColorRGBA
		    this.A = byte4
		    return
		    throw new System.NullReferenceException()
		endif
        

		System.String string5 = .ToString()

		System.String string6 = System.String.Concat("Invalid HexRGBA string for color ID '", string5, "', HexStr: ", hexColorRGBA) //(String str0, String str1, String str2, String str3)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string6) //(String message)


