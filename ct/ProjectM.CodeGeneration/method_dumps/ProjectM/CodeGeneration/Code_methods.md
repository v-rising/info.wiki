Type: Code


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Code
	static System.String Field(System.Type fieldType, System.String fieldName, System.String defaultValue)

		System.String niceName = ProjectM.CodeGeneration.CodeHelper.GetNiceName(fieldType) //(Type type)
		ulong local6 = 0

		System.String string = ProjectM.CodeGeneration.Code.Field(local6, niceName, fieldName, defaultValue) //(Accessor accessor, String fieldType, String fieldName, String defaultValue)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Code
	static System.String Field(System.String fieldType, System.String fieldName, System.String defaultValue)
		ulong local4 = 0

		System.String string = ProjectM.CodeGeneration.Code.Field(local4, fieldType, fieldName, defaultValue) //(Accessor accessor, String fieldType, String fieldName, String defaultValue)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Code
	static System.String Field(System.String fieldName, System.String defaultValue)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()
		ulong local5 = 0

		System.String string = ProjectM.CodeGeneration.Code.Field(local5, typeFromHandle, fieldName, defaultValue) //(Accessor accessor, Type fieldType, String fieldName, String defaultValue)
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Code
	static System.String Field(ProjectM.CodeGeneration.Accessor accessor, System.Type fieldType, System.String fieldName, System.String defaultValue)
		System.Int32 local4 = accessor.value__

		System.String niceName = ProjectM.CodeGeneration.CodeHelper.GetNiceName(fieldType) //(Type type)

		System.String string = ProjectM.CodeGeneration.Code.Field()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Code
	static System.String Field(ProjectM.CodeGeneration.Accessor accessor, System.String fieldName, System.String defaultValue)
		System.Int32 local3 = accessor.value__

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.String string = ProjectM.CodeGeneration.Code.Field()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Code
	static System.String Field(ProjectM.CodeGeneration.Accessor accessor, System.String fieldType, System.String fieldName, System.String defaultValue)
		System.Int32 local4 = accessor.value__

		System.String accessorText = ProjectM.CodeGeneration.Code.GetAccessorText()

		if (defaultValue != 0)
		    System.String[] local7 = new System.String[7]

		    if (accessorText != 0)

		        if (local7 == 0)
                    goto INSN_185E72F3A
                endif
		    endif
            
		    local7[0] = accessorText

		    if (fieldType == 0)
                goto INSN_185E72C8A
            endif

		    if (local7 == 0)
                goto INSN_185E72F5A
            endif

		    INSN_185E72C8A:
		    local7[1] = fieldType

		    if (" " == 0)
                goto INSN_185E72CCE
            endif

		    if (" " == 0)
                goto INSN_185E72F7A
            endif

		    INSN_185E72CCE:
		    local7[2] = " "

		    if (fieldName == 0)
                goto INSN_185E72D04
            endif

		    if (" " == 0)
                goto INSN_185E72F9A
            endif

		    INSN_185E72D04:
		    local7[3] = fieldName

		    if (" = " == 0)
                goto INSN_185E72D48
            endif

		    if (" = " == 0)
                goto INSN_185E72FBA
            endif

		    INSN_185E72D48:
		    local7[4] = " = "

		    if (" = " == 0)
                goto INSN_185E72FDA
            endif
		    local7[5] = defaultValue

		    if (";" == 0)
                goto INSN_185E72DBD
            endif

		    if (";" == 0)
                goto INSN_185E72FFA
            endif

		    INSN_185E72DBD:
		else
		    System.String[] local8 = new System.String[5]

		    if (accessorText != 0)

		        if (local8 == 0)
                    goto INSN_185E7301A
                endif
		    endif
            
		    local8[0] = accessorText

		    if (fieldType == 0)
                goto INSN_185E72E39
            endif

		    if (local8 == 0)
                goto INSN_185E7303A
            endif

		    INSN_185E72E39:
		    local8[1] = fieldType

		    if (" " == 0)
                goto INSN_185E72E7D
            endif

		    if (" " == 0)
                goto INSN_185E7305A
            endif

		    INSN_185E72E7D:
		    local8[2] = " "

		    if (fieldName == 0)
                goto INSN_185E72EB3
            endif

		    if (" " == 0)
                goto INSN_185E7307A
            endif

		    INSN_185E72EB3:
		    local8[3] = fieldName

		    if (";" == 0)
                goto INSN_185E72EF7
            endif

		    if (";" == 0)
                goto INSN_185E7309A
            endif

		    INSN_185E72EF7:
		endif
        
		local8[4] = ";"

		System.String string = System.String.Concat(local8) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_185E72F3A:

		INSN_185E72F5A:

		INSN_185E72F7A:

		INSN_185E72F9A:

		INSN_185E72FBA:

		INSN_185E72FDA:

		INSN_185E72FFA:

		INSN_185E7301A:

		INSN_185E7303A:

		INSN_185E7305A:

		INSN_185E7307A:

		INSN_185E7309A:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.Code
	static System.String GetAccessorText(ProjectM.CodeGeneration.Accessor accessor)
		System.Int32 local1 = accessor.value__

		System.Boolean boolean = .HasFlag()

		if (boolean != False)

		    System.String string = System.String.Concat("", "partial ") //(String str0, String str1)
		endif
        

		System.Boolean boolean2 = boolean.HasFlag()

		if (boolean2 == False)
            goto INSN_185E73202
        endif

		System.String string2 = System.String.Concat("", "protected ") //(String str0, String str1)

		INSN_185E73202:

		System.Boolean boolean3 = string2.HasFlag()

		if (boolean3 == False)
            goto INSN_185E7325F
        endif

		System.String string3 = System.String.Concat(string2, "internal ") //(String str0, String str1)

		INSN_185E7325F:

		System.Boolean boolean4 = string3.HasFlag()

		if (boolean4 == False)
            goto INSN_185E732BC
        endif

		System.String string4 = System.String.Concat(string3, "public ") //(String str0, String str1)

		INSN_185E732BC:

		System.Boolean boolean5 = string4.HasFlag()

		if (boolean5 == False)
            goto INSN_185E73319
        endif

		System.String string5 = System.String.Concat(string4, "private ") //(String str0, String str1)

		INSN_185E73319:

		System.Boolean boolean6 = string5.HasFlag()

		if (boolean6 == False)
            goto INSN_185E73372
        endif

		System.String string6 = System.String.Concat(string5, "static ") //(String str0, String str1)

		INSN_185E73372:
		return string6
		throw new System.NullReferenceException()


