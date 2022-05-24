Type: StunBase64Utils


	Generated Pseudocode:

	Declaring Type: StunShared.StunBase64Utils
	static System.Byte[] DecodeSafe(System.String input)

		System.String string = input.Replace({'95' (constant value of type System.Char)}, null) //(Char oldChar, Char newChar)

		System.String string2 = string.Replace({'45' (constant value of type System.Char)}, null) //(Char oldChar, Char newChar)
		System.Int32 m_stringLength = input.m_stringLength

		if (string < 0)
		    m_stringLength += 1
		endif
        

		if (m_stringLength != 2)
            goto INSN_1822BF3AF
        endif

		INSN_1822BF3AF:

		if (m_stringLength != 3)
            goto INSN_1822BF3C9
        endif

		System.String string3 = System.String.Concat(string2, "=") //(String str0, String str1)

		INSN_1822BF3C9:

		System.Byte[] byteArray = System.Convert.FromBase64String(string3) //(String s)
		return byteArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.StunBase64Utils
	static System.String EncodeSafe(System.Byte[] input)

		System.String string = System.Convert.ToBase64String(input) //(Byte[] inArray)
		System.Char[] local3 = new System.Char[1]
		local3[0] = 61
		ulong local4 = 0

		System.String string2 = string.TrimEnd(local3) //(Char[] trimChars)

		System.String string3 = string2.Replace({'43' (constant value of type System.Char)}, local4) //(Char oldChar, Char newChar)

		System.String string4 = string3.Replace({'47' (constant value of type System.Char)}, local4) //(Char oldChar, Char newChar)
		return string4
		throw new System.NullReferenceException()


