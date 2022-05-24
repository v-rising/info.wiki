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
                    goto INSN_18452F30A
                endif
		    endif
            
		    local7[0] = accessorText

		    if (fieldType == 0)
                goto INSN_18452F05A
            endif

		    if (local7 == 0)
                goto INSN_18452F32A
            endif

		    INSN_18452F05A:
		    local7[1] = fieldType

		    if (" " == 0)
                goto INSN_18452F09E
            endif

		    if (" " == 0)
                goto INSN_18452F34A
            endif

		    INSN_18452F09E:
		    local7[2] = " "

		    if (fieldName == 0)
                goto INSN_18452F0D4
            endif

		    if (" " == 0)
                goto INSN_18452F36A
            endif

		    INSN_18452F0D4:
		    local7[3] = fieldName

		    if (" = " == 0)
                goto INSN_18452F118
            endif

		    if (" = " == 0)
                goto INSN_18452F38A
            endif

		    INSN_18452F118:
		    local7[4] = " = "

		    if (" = " == 0)
                goto INSN_18452F3AA
            endif
		    local7[5] = defaultValue

		    if (";" == 0)
                goto INSN_18452F18D
            endif

		    if (";" == 0)
                goto INSN_18452F3CA
            endif

		    INSN_18452F18D:
		else
		    System.String[] local8 = new System.String[5]

		    if (accessorText != 0)

		        if (local8 == 0)
                    goto INSN_18452F3EA
                endif
		    endif
            
		    local8[0] = accessorText

		    if (fieldType == 0)
                goto INSN_18452F209
            endif

		    if (local8 == 0)
                goto INSN_18452F40A
            endif

		    INSN_18452F209:
		    local8[1] = fieldType

		    if (" " == 0)
                goto INSN_18452F24D
            endif

		    if (" " == 0)
                goto INSN_18452F42A
            endif

		    INSN_18452F24D:
		    local8[2] = " "

		    if (fieldName == 0)
                goto INSN_18452F283
            endif

		    if (" " == 0)
                goto INSN_18452F44A
            endif

		    INSN_18452F283:
		    local8[3] = fieldName

		    if (";" == 0)
                goto INSN_18452F2C7
            endif

		    if (";" == 0)
                goto INSN_18452F46A
            endif

		    INSN_18452F2C7:
		endif
        
		local8[4] = ";"

		System.String string = System.String.Concat(local8) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_18452F30A:

		INSN_18452F32A:

		INSN_18452F34A:

		INSN_18452F36A:

		INSN_18452F38A:

		INSN_18452F3AA:

		INSN_18452F3CA:

		INSN_18452F3EA:

		INSN_18452F40A:

		INSN_18452F42A:

		INSN_18452F44A:

		INSN_18452F46A:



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
            goto INSN_18452F5D2
        endif

		System.String string2 = System.String.Concat("", "protected ") //(String str0, String str1)

		INSN_18452F5D2:

		System.Boolean boolean3 = string2.HasFlag()

		if (boolean3 == False)
            goto INSN_18452F62F
        endif

		System.String string3 = System.String.Concat(string2, "internal ") //(String str0, String str1)

		INSN_18452F62F:

		System.Boolean boolean4 = string3.HasFlag()

		if (boolean4 == False)
            goto INSN_18452F68C
        endif

		System.String string4 = System.String.Concat(string3, "public ") //(String str0, String str1)

		INSN_18452F68C:

		System.Boolean boolean5 = string4.HasFlag()

		if (boolean5 == False)
            goto INSN_18452F6E9
        endif

		System.String string5 = System.String.Concat(string4, "private ") //(String str0, String str1)

		INSN_18452F6E9:

		System.Boolean boolean6 = string5.HasFlag()

		if (boolean6 == False)
            goto INSN_18452F742
        endif

		System.String string6 = System.String.Concat(string5, "static ") //(String str0, String str1)

		INSN_18452F742:
		return string6
		throw new System.NullReferenceException()


