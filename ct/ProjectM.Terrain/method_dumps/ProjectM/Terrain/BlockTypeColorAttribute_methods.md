Type: BlockTypeColorAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BlockTypeColorAttribute
	System.Void .ctor(System.String hex)
		ulong local2 = 0

		base..ctor()

		[instruction error - managed method being called is null]

		if ("Invalid color format '" == 0)

		    if (hex.m_stringLength == 7)
		        ulong local6 = 0

		        System.Char chars = hex.Chars

		        if (chars == constant10)
		            System.Int32 1 = 1
		            System.Int32 2 = 2

		            System.String string = hex.Substring(1, 2) //(Int32 startIndex, Int32 length)
		            System.Int32 3 = 3
		            System.Int32 2 = 2

		            System.String string2 = hex.Substring(3, 2) //(Int32 startIndex, Int32 length)
		            System.Int32 5 = 5
		            System.Int32 2 = 2

		            System.String string3 = hex.Substring(5, 2) //(Int32 startIndex, Int32 length)
		            ulong local14 = 0

		            System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		            System.Boolean boolean = System.Int32.TryParse(string, 515, invariantCulture, local2) //(String s, NumberStyles style, IFormatProvider provider, Int32& result)

		            if (boolean != False)
		                ulong local17 = 0

		                System.Globalization.CultureInfo invariantCulture2 = System.Globalization.CultureInfo.InvariantCulture

		                System.Boolean boolean2 = System.Int32.TryParse(string2, 515, invariantCulture2, local2) //(String s, NumberStyles style, IFormatProvider provider, Int32& result)

		                if (boolean2 != False)
		                    ulong local20 = 0

		                    System.Globalization.CultureInfo invariantCulture3 = System.Globalization.CultureInfo.InvariantCulture

		                    System.Boolean boolean3 = System.Int32.TryParse(string3, 515, invariantCulture3, local2) //(String s, NumberStyles style, IFormatProvider provider, Int32& result)

		                    if (boolean3 != False)

		                        [instruction error - managed method being called is null]

		                        UnityEngine.Color color = UnityEngine.Color32.op_Implicit()
		                        this.Color = constant41
		                        return
		                    endif
                            

		                    System.String string4 = System.String.Concat("Invalid color format '", hex, "'") //(String str0, String str1, String str2)

		                    UnityEngine.Debug.LogError(string4) //(Object message)

		                    UnityEngine.Color magenta = UnityEngine.Color.magenta
		                endif
                        

		                System.String string5 = System.String.Concat("Invalid color format '", hex, "'") //(String str0, String str1, String str2)

		                UnityEngine.Debug.LogError(string5) //(Object message)

		                UnityEngine.Color magenta2 = UnityEngine.Color.magenta
		                this.Color = constant58
		                return
		                throw new System.NullReferenceException()


