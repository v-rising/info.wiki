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
                    goto INSN_181C6C0B4
                endif
		    endif
            
		    local9[0] = "netBuffer."

		    if (constant30 == 0)
                goto INSN_181C6BD8A
            endif

		    if ("netBuffer." == 0)
                goto INSN_181C6C0D4
            endif

		    INSN_181C6BD8A:
		    local9[1] = constant30

		    if ("((" == 0)
                goto INSN_181C6BDCE
            endif

		    if ("((" == 0)
                goto INSN_181C6C0F4
            endif

		    INSN_181C6BDCE:
		    local9[2] = "(("

		    if (local8 == 0)
                goto INSN_181C6BE09
            endif

		    if ("((" == 0)
                goto INSN_181C6C114
            endif

		    INSN_181C6BE09:
		    local9[3] = local8

		    if (")" == 0)
                goto INSN_181C6BE4D
            endif

		    if (")" == 0)
                goto INSN_181C6C134
            endif

		    INSN_181C6BE4D:
		    local9[4] = ")"

		    if (enumFieldName == 0)
                goto INSN_181C6BE83
            endif

		    if (")" == 0)
                goto INSN_181C6C154
            endif

		    INSN_181C6BE83:
		    local9[5] = enumFieldName

		    if (");" == 0)
                goto INSN_181C6BEC7
            endif

		    if (");" == 0)
                goto INSN_181C6C174
            endif

		    INSN_181C6BEC7:
		    local9[6] = ");"

		    System.String string = System.String.Concat(local9) //(String[] values)
		else
		    System.Object[] local12 = new System.Object[5]

		    if (constant71 != 0)

		        if (local12 == 0)
                    goto INSN_181C6C19A
                endif
		    endif
            
		    local12[0] = constant71

		    if (constant77 == 0)
                goto INSN_181C6BF94
            endif

		    if (constant77 == 0)
                goto INSN_181C6C1BA
            endif

		    INSN_181C6BF94:
		    local12[1] = constant77

		    if (constant85 == 0)
                goto INSN_181C6BFEC
            endif

		    if (constant85 == 0)
                goto INSN_181C6C1DA
            endif

		    INSN_181C6BFEC:
		    local12[2] = constant85

		    if (local8 == 0)
                goto INSN_181C6C027
            endif

		    if (constant85 == 0)
                goto INSN_181C6C1FA
            endif

		    INSN_181C6C027:
		    local12[3] = local8

		    if (enumFieldName == 0)
                goto INSN_181C6C05D
            endif

		    if (constant85 == 0)
                goto INSN_181C6C21A
            endif

		    INSN_181C6C05D:
		    local12[4] = enumFieldName

		    System.String string2 = System.String.Format("netBuffer.{0}({1}, {2}, ({3}){4});", local12) //(String format, Object[] args)
		endif
        

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_181C6C0B4:

		INSN_181C6C0D4:

		INSN_181C6C0F4:

		INSN_181C6C114:

		INSN_181C6C134:

		INSN_181C6C154:

		INSN_181C6C174:

		INSN_181C6C19A:

		INSN_181C6C1BA:

		INSN_181C6C1DA:

		INSN_181C6C1FA:

		INSN_181C6C21A:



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
                    goto INSN_181C6B9F0
                endif
		    endif
            
		    local8[0] = enumFieldName

		    if (" = (" == 0)
                goto INSN_181C6B6D1
            endif

		    if (" = (" == 0)
                goto INSN_181C6BA10
            endif

		    INSN_181C6B6D1:
		    local8[1] = " = ("

		    System.String name = enumType.Name

		    if (name == 0)
                goto INSN_181C6B726
            endif

		    if (name == 0)
                goto INSN_181C6BA30
            endif

		    INSN_181C6B726:
		    local8[2] = name

		    if (")netBuffer." == 0)
                goto INSN_181C6B76A
            endif

		    if (")netBuffer." == 0)
                goto INSN_181C6BA50
            endif

		    INSN_181C6B76A:
		    local8[3] = ")netBuffer."

		    if (deserializeFunctionName == 0)
                goto INSN_181C6B7A5
            endif

		    if (")netBuffer." == 0)
                goto INSN_181C6BA70
            endif

		    INSN_181C6B7A5:
		    local8[4] = deserializeFunctionName

		    if ("();" == 0)
                goto INSN_181C6B7E9
            endif

		    if ("();" == 0)
                goto INSN_181C6BA90
            endif

		    INSN_181C6B7E9:
		    local8[5] = "();"

		    System.String string = System.String.Concat(local8) //(String[] values)
		else
		    System.Object[] local12 = new System.Object[5]

		    if (enumFieldName != 0)

		        if (local12 == 0)
                    goto INSN_181C6BAB6
                endif
		    endif
            
		    local12[0] = enumFieldName

		    System.String name2 = enumType.Name

		    if (name2 == 0)
                goto INSN_181C6B8A9
            endif

		    if (name2 == 0)
                goto INSN_181C6BAD6
            endif

		    INSN_181C6B8A9:
		    local12[1] = name2

		    if (deserializeFunctionName == 0)
                goto INSN_181C6B8E4
            endif

		    if (name2 == 0)
                goto INSN_181C6BAF6
            endif

		    INSN_181C6B8E4:
		    local12[2] = deserializeFunctionName

		    if (constant82 == 0)
                goto INSN_181C6B941
            endif

		    if (constant82 == 0)
                goto INSN_181C6BB16
            endif

		    INSN_181C6B941:
		    local12[3] = constant82

		    if (constant90 == 0)
                goto INSN_181C6B999
            endif

		    if (constant90 == 0)
                goto INSN_181C6BB36
            endif

		    INSN_181C6B999:
		    local12[4] = constant90

		    System.String string2 = System.String.Format("{0} = ({1})netBuffer.{2}({3}, {4});", local12) //(String format, Object[] args)
		endif
        

		segment.Row(string2) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_181C6B9F0:

		INSN_181C6BA10:

		INSN_181C6BA30:

		INSN_181C6BA50:

		INSN_181C6BA70:

		INSN_181C6BA90:

		INSN_181C6BAB6:

		INSN_181C6BAD6:

		INSN_181C6BAF6:

		INSN_181C6BB16:

		INSN_181C6BB36:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SyncEnum
	static System.String GenerateServerEqualsCheck(System.Type enumType, System.String variable1, System.String variable2, ProjectM.Network.SyncEnumType syncEnumType)
		System.Int32 local4 = syncEnumType.value__

		if (constant1 == 0)
		endif
        

		ProjectM.Network.SyncEnum/EnumAnalyzeResult analyzedEnumData = ProjectM.Network.SyncEnum.GetAnalyzedEnumData()
		System.String[] local8 = new System.String[9]

		if ("((" == 0)
            goto INSN_181C6C3DC
        endif

		if ("((" == 0)
            goto INSN_181C6C607
        endif

		INSN_181C6C3DC:
		local8[0] = "(("

		if (local7 == 0)
            goto INSN_181C6C417
        endif

		if ("((" == 0)
            goto INSN_181C6C627
        endif

		INSN_181C6C417:
		local8[1] = local7

		if (")" == 0)
            goto INSN_181C6C45B
        endif

		if (")" == 0)
            goto INSN_181C6C647
        endif

		INSN_181C6C45B:
		local8[2] = ")"

		if (variable1 == 0)
            goto INSN_181C6C491
        endif

		if (")" == 0)
            goto INSN_181C6C667
        endif

		INSN_181C6C491:
		local8[3] = variable1

		if (").Equals((" == 0)
            goto INSN_181C6C4D5
        endif

		if (").Equals((" == 0)
            goto INSN_181C6C687
        endif

		INSN_181C6C4D5:
		local8[4] = ").Equals(("

		if (local7 == 0)
            goto INSN_181C6C50B
        endif

		if (").Equals((" == 0)
            goto INSN_181C6C6A7
        endif

		INSN_181C6C50B:
		local8[5] = local7

		if (")" == 0)
            goto INSN_181C6C54F
        endif

		if (")" == 0)
            goto INSN_181C6C6C7
        endif

		INSN_181C6C54F:
		local8[6] = ")"

		if (variable2 == 0)
            goto INSN_181C6C585
        endif

		if (")" == 0)
            goto INSN_181C6C6E7
        endif

		INSN_181C6C585:
		local8[7] = variable2

		if (")" == 0)
            goto INSN_181C6C5C9
        endif

		if (")" == 0)
            goto INSN_181C6C707
        endif

		INSN_181C6C5C9:
		local8[8] = ")"

		System.String string = System.String.Concat(local8) //(String[] values)
		return string
		throw new System.NullReferenceException()

		INSN_181C6C607:

		INSN_181C6C627:

		INSN_181C6C647:

		INSN_181C6C667:

		INSN_181C6C687:

		INSN_181C6C6A7:

		INSN_181C6C6C7:

		INSN_181C6C6E7:

		INSN_181C6C707:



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
                    goto INSN_181C6CB9C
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

		INSN_181C6CB9C:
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
                goto INSN_181C6D099
            endif

		    System.Array values = System.Enum.GetValues()
		    ulong local14 = 0
		    ulong local15 = 0

		    System.Int32 int32 = values.System.Collections.ICollection.get_Count()

		    if (local15 >= int32)
                goto INSN_181C6D049
            endif

		    System.Boolean boolean = ProjectM.Network.SyncEnum.TryGetValueAsLong(values, local14, underlyingType, local3) //(Array values, Int32 i, Type integralType, Int64& result)

		    if (boolean == False)
                goto INSN_181C6D13E
            endif

		    System.Int64 int64 = System.Math.Min(local3, {'9223372036854775807' (constant value of type System.Int64)}) //(Int64 val1, Int64 val2)

		    System.Int64 int642 = System.Math.Max(local3, {'9223372036854775808' (constant value of type System.Int64)}) //(Int64 val1, Int64 val2)
		    local14 += 1

		    INSN_181C6D049:
		    minValue.m_value = int64
		    maxValue.m_value = int642
		    return True

		    INSN_181C6D099:

		    if ( == 4)
                goto INSN_181C6D0B2
            endif

		    if ( != int642)
                goto INSN_181C6D0B2
            endif

		    INSN_181C6D0B2:

		    System.Array values2 = System.Enum.GetValues()

		    System.Int32 int322 = values2.System.Collections.ICollection.get_Count()

		    if (int642 >= int322)
                goto INSN_181C6D128
            endif

		    System.Boolean boolean2 = ProjectM.Network.SyncEnum.TryGetValueAsULong()

		    if (boolean2 == False)
                goto INSN_181C6D13E
            endif
		    int642 += 1

		    INSN_181C6D128:

		    if (int642 > constant64)
                goto INSN_181C6D13E
            endif
		    minValue.m_value = int642
		    maxValue.m_value = int642

		    INSN_181C6D13E:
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
                                    goto INSN_181C6D643
                                endif

		                        System.Object value = values.GetValue(i) //(Int32 index)
		                        local34 = value

		                        if (local34 <= 0x7FFFFFFFFFFFFFFF)
                                    goto INSN_181C6D4BF
                                endif
		                        ulong local35 = 0
		                        result.m_value = local35
		                    else

		                        System.Object value2 = values.GetValue(i) //(Int32 index)
		                        local39 = value2

		                        INSN_181C6D4BF:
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

		INSN_181C6D643:

		if (integralType == 0)
            goto INSN_181C6D680
        endif
		throw new System.NullReferenceException()

		INSN_181C6D680:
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
                                    goto INSN_181C6DC1E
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

		INSN_181C6DC1E:

		if (integralType == 0)
            goto INSN_181C6DC5B
        endif
		throw new System.NullReferenceException()

		INSN_181C6DC5B:
		ulong local57 = 0

		System.String string = System.String.Concat("Type ", local57, " wasn't registered as a valid enum type") //(String str0, String str1, String str2)
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string) //(String message)


