Type: SyncEnum


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	System.Void .ctor(ProjectM.Network.SyncEnumType syncEnumType, System.String fieldPostfix, System.String customSnapshotFieldName)
		System.Int32 local4 = syncEnumType.value__

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Enum' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		base..ctor(typeFromHandle, fieldPostfix, customSnapshotFieldName) //(Type fieldType, String subFieldPostfix, String customSnapshotFieldName)
		this.SyncEnumType = local4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	System.Void GenerateSerializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		//UNKNOWN CLASS OFFSET READ HERE
		ProjectM.Network.SyncEnumType syncEnumType = this.SyncEnumType
		System.Int32 local5 = syncEnumType.value__

		ProjectM.Network.SyncEnum.GenerateSerializeEnumCode()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	System.Void GenerateDeserializeCode(ProjectM.CodeGeneration.CodeSegment segment, ProjectM.Network.GenerateFieldContextData& context)
		//UNKNOWN CLASS OFFSET READ HERE
		ProjectM.Network.SyncEnumType syncEnumType = this.SyncEnumType
		System.Int32 local5 = syncEnumType.value__

		ProjectM.Network.SyncEnum.GenerateDeserializeEnumCode()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	System.String GenerateServerEqualsCheck(System.Reflection.FieldInfo targetField, System.String variable1, System.String variable2)

		System.Type fieldType = targetField.FieldType
		ProjectM.Network.SyncEnumType syncEnumType = this.SyncEnumType
		System.Int32 local6 = syncEnumType.value__

		System.String string = ProjectM.Network.SyncEnum.GenerateServerEqualsCheck()
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	System.Void SerializeAdditionalSettingsForComparison(System.Reflection.FieldInfo targetField, System.IO.BinaryWriter writer)

		System.Type fieldType = targetField.FieldType
		ProjectM.Network.SyncEnumType syncEnumType = this.SyncEnumType
		System.Int32 local6 = syncEnumType.value__

		ProjectM.Network.SyncEnum.SerializeAdditionalSettingsForComparison()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.Void GenerateSerializeEnumCode(ProjectM.CodeGeneration.CodeSegment segment, System.String enumFieldName, System.Type enumType, ProjectM.Network.SyncEnumType syncEnumType)
		System.Int32 local4 = syncEnumType.value__

		ProjectM.Network.SyncEnum/EnumAnalyzeResult analyzedEnumData = ProjectM.Network.SyncEnum.GetAnalyzedEnumData()
		System.String deserializeFunctionName = analyzedEnumData.DeserializeFunctionName

		if (analyzedEnumData == 0)
		    System.String[] local9 = new System.String[7]

		    if ("netBuffer." != 0)

		        if ("netBuffer." == 0)
                    goto INSN_1836F5934
                endif
		    endif
            
		    local9[0] = "netBuffer."

		    if (constant30 == 0)
                goto INSN_1836F560A
            endif

		    if ("netBuffer." == 0)
                goto INSN_1836F5954
            endif

		    INSN_1836F560A:
		    local9[1] = constant30

		    if ("((" == 0)
                goto INSN_1836F564E
            endif

		    if ("((" == 0)
                goto INSN_1836F5974
            endif

		    INSN_1836F564E:
		    local9[2] = "(("

		    if (local8 == 0)
                goto INSN_1836F5689
            endif

		    if ("((" == 0)
                goto INSN_1836F5994
            endif

		    INSN_1836F5689:
		    local9[3] = local8

		    if (")" == 0)
                goto INSN_1836F56CD
            endif

		    if (")" == 0)
                goto INSN_1836F59B4
            endif

		    INSN_1836F56CD:
		    local9[4] = ")"

		    if (enumFieldName == 0)
                goto INSN_1836F5703
            endif

		    if (")" == 0)
                goto INSN_1836F59D4
            endif

		    INSN_1836F5703:
		    local9[5] = enumFieldName

		    if (");" == 0)
                goto INSN_1836F5747
            endif

		    if (");" == 0)
                goto INSN_1836F59F4
            endif

		    INSN_1836F5747:
		    local9[6] = ");"

		    System.String string = System.String.Concat(local9) //(String[] values)
		else
		    System.Object[] local12 = new System.Object[5]

		    if (constant71 != 0)

		        if (local12 == 0)
                    goto INSN_1836F5A1A
                endif
		    endif
            
		    local12[0] = constant71

		    if (constant77 == 0)
                goto INSN_1836F5814
            endif

		    if (constant77 == 0)
                goto INSN_1836F5A3A
            endif

		    INSN_1836F5814:
		    local12[1] = constant77

		    if (constant85 == 0)
                goto INSN_1836F586C
            endif

		    if (constant85 == 0)
                goto INSN_1836F5A5A
            endif

		    INSN_1836F586C:
		    local12[2] = constant85

		    if (local8 == 0)
                goto INSN_1836F58A7
            endif

		    if (constant85 == 0)
                goto INSN_1836F5A7A
            endif

		    INSN_1836F58A7:
		    local12[3] = local8

		    if (enumFieldName == 0)
                goto INSN_1836F58DD
            endif

		    if (constant85 == 0)
                goto INSN_1836F5A9A
            endif

		    INSN_1836F58DD:
		    local12[4] = enumFieldName

		    System.String string2 = System.String.Format("netBuffer.{0}({1}, {2}, ({3}){4});", local12) //(String format, Object[] args)
		endif
        

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_1836F5934:

		INSN_1836F5954:

		INSN_1836F5974:

		INSN_1836F5994:

		INSN_1836F59B4:

		INSN_1836F59D4:

		INSN_1836F59F4:

		INSN_1836F5A1A:

		INSN_1836F5A3A:

		INSN_1836F5A5A:

		INSN_1836F5A7A:

		INSN_1836F5A9A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.Void GenerateDeserializeEnumCode(ProjectM.CodeGeneration.CodeSegment segment, System.String enumFieldName, System.Type enumType, ProjectM.Network.SyncEnumType syncEnumType)
		System.Int32 local4 = syncEnumType.value__

		ProjectM.Network.SyncEnum/EnumAnalyzeResult analyzedEnumData = ProjectM.Network.SyncEnum.GetAnalyzedEnumData()
		System.String deserializeFunctionName = analyzedEnumData.DeserializeFunctionName

		if (analyzedEnumData == 0)
		    System.String[] local8 = new System.String[6]

		    if (enumFieldName != 0)

		        if (local8 == 0)
                    goto INSN_1836F5270
                endif
		    endif
            
		    local8[0] = enumFieldName

		    if (" = (" == 0)
                goto INSN_1836F4F51
            endif

		    if (" = (" == 0)
                goto INSN_1836F5290
            endif

		    INSN_1836F4F51:
		    local8[1] = " = ("

		    System.String name = enumType.Name

		    if (name == 0)
                goto INSN_1836F4FA6
            endif

		    if (name == 0)
                goto INSN_1836F52B0
            endif

		    INSN_1836F4FA6:
		    local8[2] = name

		    if (")netBuffer." == 0)
                goto INSN_1836F4FEA
            endif

		    if (")netBuffer." == 0)
                goto INSN_1836F52D0
            endif

		    INSN_1836F4FEA:
		    local8[3] = ")netBuffer."

		    if (deserializeFunctionName == 0)
                goto INSN_1836F5025
            endif

		    if (")netBuffer." == 0)
                goto INSN_1836F52F0
            endif

		    INSN_1836F5025:
		    local8[4] = deserializeFunctionName

		    if ("();" == 0)
                goto INSN_1836F5069
            endif

		    if ("();" == 0)
                goto INSN_1836F5310
            endif

		    INSN_1836F5069:
		    local8[5] = "();"

		    System.String string = System.String.Concat(local8) //(String[] values)
		else
		    System.Object[] local12 = new System.Object[5]

		    if (enumFieldName != 0)

		        if (local12 == 0)
                    goto INSN_1836F5336
                endif
		    endif
            
		    local12[0] = enumFieldName

		    System.String name2 = enumType.Name

		    if (name2 == 0)
                goto INSN_1836F5129
            endif

		    if (name2 == 0)
                goto INSN_1836F5356
            endif

		    INSN_1836F5129:
		    local12[1] = name2

		    if (deserializeFunctionName == 0)
                goto INSN_1836F5164
            endif

		    if (name2 == 0)
                goto INSN_1836F5376
            endif

		    INSN_1836F5164:
		    local12[2] = deserializeFunctionName

		    if (constant82 == 0)
                goto INSN_1836F51C1
            endif

		    if (constant82 == 0)
                goto INSN_1836F5396
            endif

		    INSN_1836F51C1:
		    local12[3] = constant82

		    if (constant90 == 0)
                goto INSN_1836F5219
            endif

		    if (constant90 == 0)
                goto INSN_1836F53B6
            endif

		    INSN_1836F5219:
		    local12[4] = constant90

		    System.String string2 = System.String.Format("{0} = ({1})netBuffer.{2}({3}, {4});", local12) //(String format, Object[] args)
		endif
        

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_1836F5270:

		INSN_1836F5290:

		INSN_1836F52B0:

		INSN_1836F52D0:

		INSN_1836F52F0:

		INSN_1836F5310:

		INSN_1836F5336:

		INSN_1836F5356:

		INSN_1836F5376:

		INSN_1836F5396:

		INSN_1836F53B6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.String GenerateServerEqualsCheck(System.Type enumType, System.String variable1, System.String variable2, ProjectM.Network.SyncEnumType syncEnumType)
		System.Int32 local4 = syncEnumType.value__

		ProjectM.Network.SyncEnum/EnumAnalyzeResult analyzedEnumData = ProjectM.Network.SyncEnum.GetAnalyzedEnumData()
		System.String[] local8 = new System.String[9]

		if ("((" != 0)

		    if ("((" == 0)
                goto INSN_1836F5E87
            endif
		endif
        
		local8[0] = "(("

		if (local7 == 0)
            goto INSN_1836F5C97
        endif

		if ("((" == 0)
            goto INSN_1836F5EA7
        endif

		INSN_1836F5C97:
		local8[1] = local7

		if (")" == 0)
            goto INSN_1836F5CDB
        endif

		if (")" == 0)
            goto INSN_1836F5EC7
        endif

		INSN_1836F5CDB:
		local8[2] = ")"

		if (variable1 == 0)
            goto INSN_1836F5D11
        endif

		if (")" == 0)
            goto INSN_1836F5EE7
        endif

		INSN_1836F5D11:
		local8[3] = variable1

		if (").Equals((" == 0)
            goto INSN_1836F5D55
        endif

		if (").Equals((" == 0)
            goto INSN_1836F5F07
        endif

		INSN_1836F5D55:
		local8[4] = ").Equals(("

		if (local7 == 0)
            goto INSN_1836F5D8B
        endif

		if (").Equals((" == 0)
            goto INSN_1836F5F27
        endif

		INSN_1836F5D8B:
		local8[5] = local7

		if (")" == 0)
            goto INSN_1836F5DCF
        endif

		if (")" == 0)
            goto INSN_1836F5F47
        endif

		INSN_1836F5DCF:
		local8[6] = ")"

		if (variable2 == 0)
            goto INSN_1836F5E05
        endif

		if (")" == 0)
            goto INSN_1836F5F67
        endif

		INSN_1836F5E05:
		local8[7] = variable2

		if (")" == 0)
            goto INSN_1836F5E49
        endif

		if (")" == 0)
            goto INSN_1836F5F87
        endif

		INSN_1836F5E49:
		local8[8] = ")"

		System.String string = System.String.Concat(local8) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_1836F5E87:

		INSN_1836F5EA7:

		INSN_1836F5EC7:

		INSN_1836F5EE7:

		INSN_1836F5F07:

		INSN_1836F5F27:

		INSN_1836F5F47:

		INSN_1836F5F67:

		INSN_1836F5F87:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.Void SerializeAdditionalSettingsForComparison(System.Type enumType, System.IO.BinaryWriter writer, ProjectM.Network.SyncEnumType syncEnumType)
		System.Int32 local3 = syncEnumType.value__

		ProjectM.Network.SyncEnum/EnumAnalyzeResult analyzedEnumData = ProjectM.Network.SyncEnum.GetAnalyzedEnumData()
		System.String deserializeFunctionName = analyzedEnumData.DeserializeFunctionName

		writer.Write(local3) //(Int32 value)

		writer.Write()

		writer.Write()

		writer.Write()

		writer.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<System.Type,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.Type,System.String>()

		dictionary..ctor()
		ProjectM.Network.SyncEnum._DeserializeFunctions = dictionary
		System.Collections.Generic.Dictionary`2<ProjectM.Network.SyncEnum/SerializedEnumId,ProjectM.Network.SyncEnum/EnumAnalyzeResult> dictionary2 = new System.Collections.Generic.Dictionary`2<ProjectM.Network.SyncEnum/SerializedEnumId,ProjectM.Network.SyncEnum/EnumAnalyzeResult>()

		dictionary2..ctor()
		 += 8
		ProjectM.Network.SyncEnum._DeserializeFunctions = dictionary2
		System.Collections.Generic.Dictionary`2<System.Type,System.String> _DeserializeFunctions = ProjectM.Network.SyncEnum._DeserializeFunctions

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Byte' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Type,System.String> _DeserializeFunctions2 = ProjectM.Network.SyncEnum._DeserializeFunctions

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Int16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Type,System.String> _DeserializeFunctions3 = ProjectM.Network.SyncEnum._DeserializeFunctions

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Type,System.String> _DeserializeFunctions4 = ProjectM.Network.SyncEnum._DeserializeFunctions

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Int64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Type,System.String> _DeserializeFunctions5 = ProjectM.Network.SyncEnum._DeserializeFunctions

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'UInt16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Type,System.String> _DeserializeFunctions6 = ProjectM.Network.SyncEnum._DeserializeFunctions

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'UInt32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		throw new System.NullReferenceException()
		System.Collections.Generic.Dictionary`2<System.Type,System.String> _DeserializeFunctions7 = ProjectM.Network.SyncEnum._DeserializeFunctions

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'UInt64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		_DeserializeFunctions7.set_Item(typeFromHandle7, "ReadUInt64") //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static ProjectM.Network.SyncEnum/EnumAnalyzeResult GetAnalyzedEnumData(ProjectM.Network.SyncEnumType syncEnumType, System.Type enumType)
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<ProjectM.Network.SyncEnum/SerializedEnumId,ProjectM.Network.SyncEnum/EnumAnalyzeResult> _EnumData = ProjectM.Network.SyncEnum._EnumData

		System.Boolean boolean = _EnumData.TryGetValue()

		if (boolean == False)

		    System.Boolean boolean2 = ProjectM.Network.SyncEnum.TryGetRangedIntegerValue()

		    if (boolean2 == False)

		        System.Type underlyingType = System.Enum.GetUnderlyingType()
		        System.Collections.Generic.Dictionary`2<System.Type,System.String> _DeserializeFunctions = ProjectM.Network.SyncEnum._DeserializeFunctions

		        System.Boolean boolean3 = _DeserializeFunctions.TryGetValue()

		        if (boolean3 == False)
                    goto INSN_1836F641C
                endif

		        System.String niceName = ProjectM.CodeGeneration.CodeHelper.GetNiceName(underlyingType) //(Type type)
		        System.Collections.Generic.Dictionary`2<ProjectM.Network.SyncEnum/SerializedEnumId,ProjectM.Network.SyncEnum/EnumAnalyzeResult> _EnumData2 = ProjectM.Network.SyncEnum._EnumData

		        _EnumData2.set_Item()
		        syncEnumType.value__ = niceName
		        syncEnumType. = local15
		        return syncEnumType
		    endif
            
		    System.Collections.Generic.Dictionary`2<ProjectM.Network.SyncEnum/SerializedEnumId,ProjectM.Network.SyncEnum/EnumAnalyzeResult> _EnumData3 = ProjectM.Network.SyncEnum._EnumData

		    _EnumData3.set_Item()
		    syncEnumType.value__ = local17
		    syncEnumType. = local19
		endif
        
		syncEnumType.value__ = il2cppMethodInfo
		syncEnumType. = 
		throw new System.NullReferenceException()

		INSN_1836F641C:
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.Boolean TryGetRangedIntegerValue(ProjectM.Network.SyncEnum/SerializedEnumId enumId, System.Int32& minValue, System.Int32& maxValue)
		ulong local3 = 0
		minValue.m_value = local3
		maxValue.m_value = local3

		System.FlagsAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<System.FlagsAttribute>()

		if (customAttribute != 0)

		    if (customAttribute != 1)
		        //UNKNOWN CLASS OFFSET READ HERE
		          = customAttribute.

		        System.String string = System.String.Concat()

		        UnityEngine.Debug.LogWarning(string) //(Object message)
		    endif
            

		    System.Type underlyingType = System.Enum.GetUnderlyingType()

		    if (local8 == 1)
                goto INSN_1836F6919
            endif

		    System.Array values = System.Enum.GetValues()
		    ulong local14 = 0
		    ulong local15 = 0

		    System.Int32 int32 = values.System.Collections.ICollection.get_Count()

		    if (local15 >= int32)
                goto INSN_1836F68C9
            endif

		    System.Boolean boolean = ProjectM.Network.SyncEnum.TryGetValueAsLong(values, local14, underlyingType, local3) //(Array values, Int32 i, Type integralType, Int64& result)

		    if (boolean == False)
                goto INSN_1836F69BE
            endif

		    System.Int64 int64 = System.Math.Min(local3, {'9223372036854775807' (constant value of type System.Int64)}) //(Int64 val1, Int64 val2)

		    System.Int64 int642 = System.Math.Max(local3, {'9223372036854775808' (constant value of type System.Int64)}) //(Int64 val1, Int64 val2)
		    local14 += 1

		    INSN_1836F68C9:
		    minValue.m_value = int64
		    maxValue.m_value = int642
		    return True

		    INSN_1836F6919:

		    if ( == 4)
                goto INSN_1836F6932
            endif

		    if ( != int642)
                goto INSN_1836F6932
            endif

		    INSN_1836F6932:

		    System.Array values2 = System.Enum.GetValues()

		    System.Int32 int322 = values2.System.Collections.ICollection.get_Count()

		    if (int642 >= int322)
                goto INSN_1836F69A8
            endif

		    System.Boolean boolean2 = ProjectM.Network.SyncEnum.TryGetValueAsULong()

		    if (boolean2 == False)
                goto INSN_1836F69BE
            endif
		    int642 += 1

		    INSN_1836F69A8:

		    if (int642 > constant64)
                goto INSN_1836F69BE
            endif
		    minValue.m_value = int642
		    maxValue.m_value = int642

		    INSN_1836F69BE:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.Boolean TryGetValueAsLong(System.Array values, System.Int32 i, System.Type integralType, System.Int64& result)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Byte' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = integralType.Equals(typeFromHandle) //(Object obj)

		if (boolean == False)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'UInt16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = integralType.Equals(typeFromHandle2) //(Object obj)

		    if (boolean2 == False)

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'UInt32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean3 = integralType.Equals(typeFromHandle3) //(Object obj)

		        if (boolean3 == False)

		            System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Int16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean4 = integralType.Equals(typeFromHandle4) //(Object obj)

		            if (boolean4 == False)

		                System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean boolean5 = integralType.Equals(typeFromHandle5) //(Object obj)

		                if (boolean5 == False)

		                    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Int64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Boolean boolean6 = integralType.Equals(typeFromHandle6) //(Object obj)

		                    if (boolean6 == False)

		                        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'UInt64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                        System.Boolean boolean7 = integralType.Equals(typeFromHandle7) //(Object obj)

		                        if (boolean7 == False)
                                    goto INSN_1836F6EC3
                                endif

		                        System.Object value = values.GetValue(i) //(Int32 index)
		                        local34 = value

		                        if (local34 <= 0x7FFFFFFFFFFFFFFF)
                                    goto INSN_1836F6D3F
                                endif
		                        ulong local35 = 0
		                        result.m_value = local35
		                    else

		                        System.Object value2 = values.GetValue(i) //(Int32 index)
		                        local39 = value2

		                        INSN_1836F6D3F:
		                        result.m_value = local39
		                    endif
                            
		                    return True
		                endif
                        

		                System.Object value3 = values.GetValue(i) //(Int32 index)
		                local42 = value3
		            endif
                    

		            System.Object value4 = values.GetValue(i) //(Int32 index)
		        endif
                

		        System.Object value5 = values.GetValue(i) //(Int32 index)
		        local47 = value5
		    endif
            

		    System.Object value6 = values.GetValue(i) //(Int32 index)
		    local50 = value6
		endif
        

		System.Object value7 = values.GetValue(i) //(Int32 index)
		local53 = value7

		INSN_1836F6EC3:

		if (integralType == 0)
            goto INSN_1836F6F00
        endif
		throw new System.NullReferenceException()

		INSN_1836F6F00:
		ulong local55 = 0

		System.String string = System.String.Concat("Type ", local55, " wasn't registered as a valid enum type") //(String str0, String str1, String str2)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.Boolean TryGetValueAsULong(System.Array values, System.Int32 i, System.Type integralType, System.UInt64& result)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Byte' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = integralType.Equals(typeFromHandle) //(Object obj)

		if (boolean == False)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'UInt16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = integralType.Equals(typeFromHandle2) //(Object obj)

		    if (boolean2 == False)

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'UInt32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean3 = integralType.Equals(typeFromHandle3) //(Object obj)

		        if (boolean3 == False)

		            System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'UInt64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean4 = integralType.Equals(typeFromHandle4) //(Object obj)

		            if (boolean4 == False)

		                System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Int16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean boolean5 = integralType.Equals(typeFromHandle5) //(Object obj)

		                if (boolean5 == False)

		                    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Boolean boolean6 = integralType.Equals(typeFromHandle6) //(Object obj)

		                    if (boolean6 == False)

		                        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Int64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                        System.Boolean boolean7 = integralType.Equals(typeFromHandle7) //(Object obj)

		                        if (boolean7 == False)
                                    goto INSN_1836F749E
                                endif

		                        System.Object value = values.GetValue(i) //(Int32 index)
		                        local34 = value
		                        result.m_value = local34
		                        return True
		                    endif
                            

		                    System.Object value2 = values.GetValue(i) //(Int32 index)
		                    local37 = value2
		                endif
                        

		                System.Object value3 = values.GetValue(i) //(Int32 index)
		                local40 = value3
		                ulong local41 = 0
		                result.m_value = local41
		                ulong local42 = 0
		                result.m_value = local42
		            endif
                    

		            System.Object value4 = values.GetValue(i) //(Int32 index)
		            local45 = value4
		        endif
                

		        System.Object value5 = values.GetValue(i) //(Int32 index)
		        local48 = value5
		    endif
            

		    System.Object value6 = values.GetValue(i) //(Int32 index)
		    local51 = value6
		endif
        

		System.Object value7 = values.GetValue(i) //(Int32 index)
		local54 = value7
		throw new System.NullReferenceException()

		INSN_1836F749E:

		if (integralType == 0)
            goto INSN_1836F74DB
        endif
		throw new System.NullReferenceException()

		INSN_1836F74DB:
		ulong local57 = 0

		System.String string = System.String.Concat("Type ", local57, " wasn't registered as a valid enum type") //(String str0, String str1, String str2)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string) //(String message)


