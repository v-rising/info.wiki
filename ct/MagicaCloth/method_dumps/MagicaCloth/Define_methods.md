Type: Define


	Generated Pseudocode:

	Declaring Type: MagicaCloth.Define
	static System.Boolean IsNormal(MagicaCloth.Define/Error err)
		System.Boolean local1 = err == 0
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.Define
	static System.Boolean IsError(MagicaCloth.Define/Error err)

		if (err == 0)
		    ulong local1 = 0
		    return local1
		endif
        
		System.Boolean local2 = err < 0x4E20
		return local2



	Generated Pseudocode:

	Declaring Type: MagicaCloth.Define
	static System.Boolean IsWarning(MagicaCloth.Define/Error err)
		System.Boolean local1 = err <= 0x4E20
		return local1



	Generated Pseudocode:

	Declaring Type: MagicaCloth.Define
	static System.String GetErrorMessage(MagicaCloth.Define/Error err)
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor(512) //(Int32 capacity)

		if (constant16 != 0)
		endif
        

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendFormat()

		if (local4 != 100)
            goto INSN_183B111C4
        endif

		System.Text.StringBuilder stringBuilder3 = stringBuilder.Clear()

		INSN_183B111C4:

		if (stringBuilder3 != 0x579)
            goto INSN_183B111DE
        endif

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine()

		INSN_183B111DE:

		if (stringBuilder4 != 0x4E22)
            goto INSN_183B11239
        endif

		System.Text.StringBuilder stringBuilder5 = stringBuilder.Clear()

		System.Text.StringBuilder stringBuilder6 = stringBuilder.Append("Old data format!") //(String value)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine()

		System.Text.StringBuilder stringBuilder8 = stringBuilder.Append("It may not work or the latest features may not be available.") //(String value)

		System.Text.StringBuilder stringBuilder9 = stringBuilder.AppendLine()

		System.Text.StringBuilder stringBuilder10 = stringBuilder.Append("It is recommended to press the [Create] button and rebuild the data.") //(String value)

		INSN_183B11239:

		System.String string = stringBuilder.ToString()
		return string
		throw new System.NullReferenceException()


