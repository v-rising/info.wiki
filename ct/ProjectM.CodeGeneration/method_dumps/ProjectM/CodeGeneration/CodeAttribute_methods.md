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
            goto INSN_185E6AEA6
        endif
		System.Int64 local10 = 5
		System.String[] local11 = new System.String[5]

		if ("[" == 0)
            goto INSN_185E6AD7C
        endif

		if ("[" == 0)
            goto INSN_185E6AED4
        endif

		INSN_185E6AD7C:
		local11[0] = "["

		if (type == 0)
            goto INSN_185E6ADB2
        endif

		if ("[" == 0)
            goto INSN_185E6AEF4
        endif

		INSN_185E6ADB2:
		local11[1] = type

		if ("(" == 0)
            goto INSN_185E6ADF6
        endif

		if ("(" == 0)
            goto INSN_185E6AF14
        endif

		INSN_185E6ADF6:
		local11[2] = "("
		System.String parameters2 = this.Parameters

		if (parameters2 == 0)
            goto INSN_185E6AE30
        endif

		if ("(" == 0)
            goto INSN_185E6AF34
        endif

		INSN_185E6AE30:
		local11[3] = parameters2

		if (")]" == 0)
            goto INSN_185E6AE74
        endif

		if (")]" == 0)
            goto INSN_185E6AF54
        endif

		INSN_185E6AE74:
		local11[4] = ")]"

		System.String string2 = System.String.Concat(local11) //(String[] values)
		return string2

		INSN_185E6AEA6:

		System.String string3 = System.String.Concat("[", parameters2, "]") //(String str0, String str1, String str2)
		return string3
		throw new System.NullReferenceException()

		INSN_185E6AED4:

		INSN_185E6AEF4:

		INSN_185E6AF14:

		INSN_185E6AF34:

		INSN_185E6AF54:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeAttribute
	System.Void .ctor()

		base..ctor()
		return


