Type: CodeAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeAttribute
	System.String ToString()
		System.String type = this.Type

		System.Boolean boolean = type.EndsWith("Attribute") //(String value)

		if (boolean != False)
		    System.Int32 m_stringLength = type.m_stringLength

		    System.String string = type.Remove(m_stringLength) //(Int32 startIndex)
		endif
        
		System.String parameters = this.Parameters

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(parameters) //(String value)

		if (isNullOrEmpty != False)
            goto INSN_184527276
        endif
		System.Int64 local10 = 5
		System.String[] local11 = new System.String[5]

		if ("[" == 0)
            goto INSN_18452714C
        endif

		if ("[" == 0)
            goto INSN_1845272A4
        endif

		INSN_18452714C:
		local11[0] = "["

		if (type == 0)
            goto INSN_184527182
        endif

		if ("[" == 0)
            goto INSN_1845272C4
        endif

		INSN_184527182:
		local11[1] = type

		if ("(" == 0)
            goto INSN_1845271C6
        endif

		if ("(" == 0)
            goto INSN_1845272E4
        endif

		INSN_1845271C6:
		local11[2] = "("
		System.String parameters2 = this.Parameters

		if (parameters2 == 0)
            goto INSN_184527200
        endif

		if ("(" == 0)
            goto INSN_184527304
        endif

		INSN_184527200:
		local11[3] = parameters2

		if (")]" == 0)
            goto INSN_184527244
        endif

		if (")]" == 0)
            goto INSN_184527324
        endif

		INSN_184527244:
		local11[4] = ")]"

		System.String string2 = System.String.Concat(local11) //(String[] values)
		return string2

		INSN_184527276:

		System.String string3 = System.String.Concat("[", parameters2, "]") //(String str0, String str1, String str2)
		return string3
		throw new System.NullReferenceException()

		INSN_1845272A4:

		INSN_1845272C4:

		INSN_1845272E4:

		INSN_184527304:

		INSN_184527324:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeAttribute
	System.Void .ctor()

		base..ctor()
		return


