Type: LocalizationStringBuilderResource


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizationStringBuilderResource
	static System.Object GetValueFromFieldPath(UnityEngine.Object sourceObject, UnityEngine.Object c, System.String[] fields)
		. = 18446744073709551614
		ulong local5 = 0

		if (sourceObject != 0)

		    if (sourceObject != 0)
		        System.String local8 = fields[0]

		        [instruction error - managed method being called is null]

		        if (c != 0)
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            ulong local9 = 0

		            if (c != 0)
		                //UNKNOWN CLASS OFFSET READ HERE

		                if ( == Component)
		                else
		                    ulong local11 = 0
		                endif
                        
		            endif
                    

		            System.Boolean boolean = UnityEngine.Object.op_Equality()

		            if (boolean == False)
                        goto INSN_180DAD1D8
                    endif
		            ulong local16 = 0
		            return local16
		        endif
                

		        if (1 >= fields.Length)
                    goto INSN_180DAD615
                endif
		        System.String string = fields[]
		        System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		        regex..ctor("\[(.*?)\]") //(String pattern)

		        System.Text.RegularExpressions.Match match = regex.Match(string) //(String input)

		        System.Boolean success = match.Success

		        if (success == False)
                    goto INSN_180DAD5A8
                endif

		        System.String value = match.Value

		        System.String value2 = match.Value
		        System.Int32 m_stringLength = value2.m_stringLength
		        System.Int32 1 = 1

		        System.String string2 = value.Remove(m_stringLength, 1) //(Int32 startIndex, Int32 count)
		        ulong local33 = 0
		        System.Int32 1 = 1

		        System.String string3 = string2.Remove(local33, 1) //(Int32 startIndex, Int32 count)

		        System.Boolean boolean2 = System.Int32.TryParse()

		        if (boolean2 == False)
                    goto INSN_180DAD5A8
                endif

		        System.Type type = sourceObject.GetType()

		        System.String value3 = match.Value

		        System.String string4 = string.Replace(value3, "") //(String oldValue, String newValue)

		        System.Reflection.FieldInfo field = type.GetField(string4) //(String name)
		        ulong local46 = 0

		        System.Boolean boolean3 = System.Reflection.FieldInfo.op_Equality(field, local46) //(FieldInfo left, FieldInfo right)

		        if (boolean3 != False)
                    goto INSN_180DAD59C
                endif

		        System.Object value4 = field.GetValue(sourceObject) //(Object obj)

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ReorderableAttribute' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Object[] customAttributes = field.GetCustomAttributes(typeFromHandle, True) //(Type attributeType, Boolean inherit)

		        if (customAttributes.Length != 0)
                    goto INSN_180DAD449
                endif

		        System.Type fieldType = field.FieldType

		        System.Boolean isArray = fieldType.IsArray

		        if (isArray == False)
                    goto INSN_180DAD60D
                endif

		        if (isArray <= local3)
                    goto INSN_180DAD1BC
                endif
		         += 1

		        INSN_180DAD449:
		        ulong local56 = 0
		        ulong local57 = 0

		        if (isArray == False)
                    goto INSN_180DAD501
                endif

		        if (local56 != )
		            local56 += 1
		        endwhile
                
		        goto INSN_180DAD65B
                
		        local5 += 1

		        INSN_180DAD501:
		        local5 += 1

		        if (local5 == 0)
                    goto INSN_180DAD570
                endif

		        INSN_180DAD570:

		        if (local4 != 0)
                    goto INSN_180DAD661
                endif

		        if (local5 == 0)
                    goto INSN_180DAD592
                endif
		        System.Int32 -1 = 4294967295

		        INSN_180DAD592:

		        if (local60 != 0)
                    goto INSN_180DAD60D
                endif

		        INSN_180DAD59C:

		        INSN_180DAD5A8:

		        System.Type type2 = isArray.GetType()

		        System.Reflection.FieldInfo field2 = type2.GetField()

		        [instruction error - managed method being called is null]

		        if (field2 == 0)

		            System.Object value5 = field2.GetValue(isArray) //(Object obj)

		            INSN_180DAD60D:
		            local17 += 1

		            INSN_180DAD615:
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizationStringBuilderResource
	System.String GetValue(UnityEngine.Object sourceObject)
		ProjectM.UI.LocalizationStringBuilderResource/ResourceType type = this.Type
		ulong local3 = 0

		if (type != 1)

		    if (type != 0)
		        return ""
		    endif
            

		    if (this.RefType != 1)
                goto INSN_180DAD7DA
            endif
		    UnityEngine.GameObject objectReference = this.ObjectReference

		    INSN_180DAD7DA:
		    ulong local7 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(objectReference, local7) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_180DADE1E
            endif
		    System.String fieldReference = this.FieldReference

		    System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(fieldReference) //(String value)

		    if (isNullOrEmpty != False)
                goto INSN_180DADE1E
            endif
		    System.Int64 local12 = 1
		    System.String fieldReference2 = this.FieldReference
		    System.Char[] local14 = new System.Char[1]
		    System.Int64 local15 = 46
		    local14[0] = local15

		    System.String[] stringArray = fieldReference2.Split(local14) //(Char[] separator)
		    UnityEngine.Object component = this.Component

		    System.Object valueFromFieldPath = ProjectM.UI.LocalizationStringBuilderResource.GetValueFromFieldPath(objectReference, component, stringArray) //(Object sourceObject, Object c, String[] fields)

		    if (valueFromFieldPath == 0)
                goto INSN_180DADE1E
            endif

		    System.Type type2 = valueFromFieldPath.GetType()

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = type2.Equals(typeFromHandle) //(Object obj)
		    System.Int64 local27 = 32

		    if (boolean2 == False)
                goto INSN_180DADA92
            endif
		    local28 = valueFromFieldPath
		    System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers = this.Modifiers

		    while (local3 < )
		        ulong local30 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = modifiers._items
		         local32 = _items[local27]

		        System.Single value = local32.GetValue()
		          = .

		        if (_items != 0)

		            if (_items != 1)

		                if (_items != 2)

		                    if (_items == 3)

		                        if (_items != 3)
		                        else
		                        else
		                        else
		                        endif
                                
		                        System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers2 = this.Modifiers
		                        local3 += 1
		                        local27 += 8
		                    endwhile
                            
		                    ProjectM.UI.LocalizationStringBuilderResource/NumericFormat numFormat = this.NumFormat

		                    if (numFormat == 0)
                                goto INSN_180DADA5C
                            endif

		                    if (numFormat == 0)
                                goto INSN_180DADA44
                            endif

		                    if (numFormat == 0)
                                goto INSN_180DADA39
                            endif

		                    if (numFormat != 1)
                                goto INSN_180DADA92
                            endif
		                    System.Int64 local37 = Int32 * 100

		                    INSN_180DADA39:
		                    System.Int64 local38 = Int32 * 100

		                    INSN_180DADA44:

		                    System.String string = numFormat.ToString("N0") //(String format)

		                    INSN_180DADA5C:

		                    System.String string2 = numFormat.ToString()
		                    return string2

		                    INSN_180DADA92:

		                    System.Type type3 = .GetType()

		                    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Byte' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Boolean boolean3 = type3.Equals(typeFromHandle2) //(Object obj)

		                    if (boolean3 == False)
                                goto INSN_180DADC52
                            endif

		                    if ( != boolean3)
                                goto INSN_180DADE59
                            endif
		                    System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers3 = this.Modifiers

		                    if (local3 < )
		                        ulong local50 = 0

		                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                        T[] _items2 = modifiers3._items
		                         local52 = _items2[]

		                        System.Single value2 = local52.GetValue()
		                          = .

		                        if (_items2 != 0)

		                            if (_items2 != 1)

		                                if (_items2 != 2)

		                                    if (_items2 == 3)

		                                        if (_items2 != 3)
		                                        else
		                                        else
		                                        else
		                                        endif
                                                
		                                        System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers4 = this.Modifiers
		                                        local3 += 1
		                                         += 8

		                                        if (modifiers4 == 0)
		                                        endwhile
                                                
		                                        goto INSN_180DADBE1
                                                
		                                    else
		                                        ProjectM.UI.LocalizationStringBuilderResource/NumericFormat numFormat2 = this.NumFormat

		                                        if (numFormat2 != 0)

		                                            if (numFormat2 != 0)

		                                                if (numFormat2 != 0)

		                                                    if (numFormat2 == 1)
		                                                        System.Int64 local57 = Byte * 100
		                                                    else
		                                                        System.Int64 local58 = Byte * 100
		                                                    endif
                                                            

		                                                    System.String string3 = local58.ToString("N0") //(String format)
		                                                else

		                                                    System.String string4 = numFormat2.ToString("N0") //(String format)
		                                                else

		                                                    System.String string5 = numFormat2.ToString()
		                                                endif
                                                        

		                                                System.Type type4 = .GetType()

		                                                System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                                System.Boolean boolean4 = type4.Equals(typeFromHandle3) //(Object obj)

		                                                if (boolean4 == False)
                                                            goto INSN_180DADE05
                                                        endif

		                                                if ( != boolean4)
                                                            goto INSN_180DADE5F
                                                        endif
		                                                System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers5 = this.Modifiers

		                                                if (local3 < )
		                                                    ulong local72 = 0

		                                                    System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                                                    System.Single value3 = modifiers5.GetValue()
		                                                    T[] _items3 = modifiers5._items

		                                                    if (_items3 != 0)

		                                                        if (_items3 != 1)

		                                                            if (_items3 != 2)

		                                                                if (_items3 == 3)

		                                                                    if (_items3 != 3)
		                                                                    else
		                                                                    else
		                                                                    else
		                                                                    endif
                                                                            
		                                                                    System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers6 = this.Modifiers
		                                                                    local3 += 1
		                                                                     += 8

		                                                                    if (modifiers6 == 0)
		                                                                    endwhile
                                                                            
		                                                                    goto INSN_180DADD95
                                                                            
		                                                                else
		                                                                    ProjectM.UI.LocalizationStringBuilderResource/NumericFormat numFormat3 = this.NumFormat

		                                                                    if (numFormat3 != 0)

		                                                                        if (numFormat3 != 0)

		                                                                            if (numFormat3 != 0)

		                                                                                if (numFormat3 == 1)
		                                                                                endif
                                                                                        
		                                                                                System.Single local79 =  * 100
		                                                                            else
		                                                                            endif
                                                                                    

		                                                                            System.String string6 = numFormat3.ToString("G") //(String format)
		                                                                        endif
                                                                                

		                                                                        System.String string7 = System.String.Concat(string6, "%") //(String str0, String str1)
		                                                                    endif
                                                                            

		                                                                    System.String string8 = numFormat3.ToString()
		                                                                endif
                                                                        
		                                                                  = modifiers5.

		                                                                INSN_180DADE1E:
		                                                            endif
                                                                    
		                                                            System.String constantValue = this.ConstantValue
		                                                            return constantValue
		                                                            throw new System.IndexOutOfRangeException()

		                                                            INSN_180DADE59:

		                                                            INSN_180DADE5F:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizationStringBuilderResource
	System.Single GetModifiedFloat(System.Single inValue, UnityEngine.Object sourceObject)
		System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers = this.Modifiers
		ulong local4 = 0
		System.Int32 32 = 32

		while (local4 < )
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = modifiers._items
		     local8 = _items[]

		    System.Single value = local8.GetValue(sourceObject) //(Object sourceObject)
		      = .

		    if (_items != 0)

		        if (_items != 1)

		            if (_items != 2)

		                if (_items == 3)

		                    if (_items != 3)
		                    else
		                    else
		                    else
		                    endif
                            
		                    System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers2 = this.Modifiers
		                    local4 += 1
		                     += 8
		                endwhile
                        
		                value = inValue
		                return value
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizationStringBuilderResource
	System.Int32 GetModifiedInt(System.Int32 inValue, UnityEngine.Object sourceObject)
		System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers = this.Modifiers
		ulong local4 = 0
		System.Int32 32 = 32

		while (local4 < )
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = modifiers._items
		     local8 = _items[]

		    System.Single value = local8.GetValue(sourceObject) //(Object sourceObject)
		      = .

		    if (_items != 0)

		        if (_items != 1)

		            if (_items != 2)

		                if (_items == 3)

		                    if (_items != 3)
		                    else
		                    else
		                    else
		                    endif
                            
		                    System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers2 = this.Modifiers
		                    local4 += 1
		                     += 8
		                endwhile
                        
		                return modifiers2
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizationStringBuilderResource
	System.Byte GetModifiedByte(System.Byte inValue, UnityEngine.Object sourceObject)
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers = this.Modifiers
		System.Int32 32 = 32

		while (local3 < )
		    ulong local6 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = modifiers._items
		     local8 = _items[]

		    System.Single value = local8.GetValue(sourceObject) //(Object sourceObject)
		      = .

		    if (_items != 0)

		        if (_items != 1)

		            if (_items != 2)

		                if (_items == 3)

		                    if (_items != 3)
		                    else
		                    else
		                    else
		                    endif
                            
		                    System.Collections.Generic.List`1<ProjectM.UI.LocalizedStringBuilderModifier> modifiers2 = this.Modifiers
		                    local3 += 1
		                     += 8
		                endwhile
                        
		                return modifiers2
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizationStringBuilderResource
	System.Void .ctor()

		base..ctor()
		return


