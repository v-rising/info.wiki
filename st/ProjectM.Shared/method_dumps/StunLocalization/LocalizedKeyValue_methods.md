Type: LocalizedKeyValue


	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Int32 GetHashCode()
		System.String format = this.IntValue.Format
		System.String format2 = this.FloatValue.Format
		System.Type _ValueType = this._ValueType

		System.Int32 hashCode = .GetHashCode()
		return hashCode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean Equals(StunLocalization.LocalizedKeyValue other)
		System.Type _ValueType = this._ValueType

		[instruction error - managed method being called is null]

		if (Type == 0)
		    System.String string = this.Key

		    System.Boolean boolean = System.String.op_Inequality()

		    if (boolean == False)
		        System.Type _ValueType2 = this._ValueType

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean2 = _ValueType2.Equals(typeFromHandle) //(Object obj)

		        if (boolean2 != False)

		            System.Boolean boolean3 = System.String.op_Inequality()

		            if (boolean3 != False)
                        goto INSN_180DB2489
                    endif
		        endif
                
		        System.Type _ValueType3 = this._ValueType

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Object' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean4 = _ValueType3.Equals(typeFromHandle2) //(Object obj)

		        if (boolean4 == False)
                    goto INSN_180DB23B5
                endif

		        if (this.ObjectValue != boolean4)
                    goto INSN_180DB2489
                endif

		        INSN_180DB23B5:
		        System.Type _ValueType4 = this._ValueType

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean5 = _ValueType4.Equals(typeFromHandle3) //(Object obj)

		        if (boolean5 == False)
                    goto INSN_180DB241F
                endif

		        if (this.IntValue != boolean5)
                    goto INSN_180DB2489
                endif
		        System.String format = other.IntValue.Format
		        System.String format2 = this.IntValue.Format

		        System.Boolean boolean6 = System.String.op_Inequality(format2, format) //(String a, String b)

		        if (boolean6 != False)
                    goto INSN_180DB2489
                endif

		        INSN_180DB241F:
		        System.Type _ValueType5 = this._ValueType

		        System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean7 = _ValueType5.Equals(typeFromHandle4) //(Object obj)

		        if (boolean7 == False)
                    goto INSN_180DB2485
                endif

		        if (boolean7 != False)
                    goto INSN_180DB2489
                endif
		        System.String format3 = other.FloatValue.Format
		        System.String format4 = this.FloatValue.Format

		        System.Boolean boolean8 = System.String.op_Inequality(format4, format3) //(String a, String b)

		        if (boolean8 != False)
                    goto INSN_180DB2489
                endif

		        INSN_180DB2485:
		    else
		        ulong local44 = 0
		    endif
            
		    return local44



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static System.Boolean op_Inequality(StunLocalization.LocalizedKeyValue kv1, StunLocalization.LocalizedKeyValue kv2)
		System.String format = kv2.IntValue.Format
		System.String format2 = kv2.FloatValue.Format
		System.Type _ValueType = kv2._ValueType

		System.Boolean boolean = kv1.Equals()
		System.Boolean local8 = boolean == False
		return local8



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static System.Boolean op_Equality(StunLocalization.LocalizedKeyValue string1, StunLocalization.LocalizedKeyValue string2)
		System.String format = string2.IntValue.Format
		System.String format2 = string2.FloatValue.Format
		System.Type _ValueType = string2._ValueType

		System.Boolean boolean = string1.Equals()
		return boolean



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj
		        local4 = obj

		        System.Boolean boolean = this.Equals()
		        return boolean
		    endif
            
		    ulong local7 = 0
		    return local7



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static StunLocalization.LocalizedKeyValue Create(System.String key, StunLocalization.LocalizationKey value)

		System.String string = StunLocalization.Localization.Get()

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		System.String format = localizedKeyValue.IntValue.Format
		key. = constant6
		System.String format2 = localizedKeyValue.FloatValue.Format
		key.m_stringLength = format
		System.Type _ValueType = localizedKeyValue._ValueType
		key. = format2
		key. = _ValueType
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static StunLocalization.LocalizedKeyValue Create(System.String key, System.String value)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		key. = il2cppMethodInfo
		key.m_stringLength = local3
		key. = local4
		key. = typeFromHandle
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static StunLocalization.LocalizedKeyValue Create(System.String key, System.Int32 value)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		key. = local2
		key.m_stringLength = local7
		key. = local4
		key. = typeFromHandle
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static StunLocalization.LocalizedKeyValue Create(System.String key, System.Single value)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		key. = local2
		key.m_stringLength = local3
		key. = local7
		key. = typeFromHandle
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static StunLocalization.LocalizedKeyValue Create(System.String key, System.Int32 value, System.String format)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		key. = local3
		key.m_stringLength = il2cppMethodInfo
		key. = local5
		key. = typeFromHandle
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static StunLocalization.LocalizedKeyValue Create(System.String key, System.Single value, System.String format)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		key. = local3
		key.m_stringLength = local4
		key. = il2cppMethodInfo
		key. = typeFromHandle
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	static StunLocalization.LocalizedKeyValue Create(System.String key, T value)
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		key. = local2
		key.m_stringLength = local3
		key. = local4
		key. = typeFromHandle
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean UpdateValue(System.String& newValue)
		System.Type _ValueType = this._ValueType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = System.Type.op_Inequality(_ValueType, typeFromHandle) //(Type left, Type right)

		if (boolean == False)

		    System.Boolean boolean2 = System.String.op_Inequality()

		    if (boolean2 != False)
                goto INSN_180DB2970
            endif
		else

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    this._ValueType = typeFromHandle2

		    INSN_180DB2970:
		    this.StringValue = constant22
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean UpdateValue(StunLocalization.LocalizationKey& newValue)

		System.String string = StunLocalization.Localization.Get()

		System.Boolean boolean = this.UpdateValue(string) //(String& newValue)
		return boolean



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean UpdateValue(System.Int32 newValue)
		System.Type _ValueType = this._ValueType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = System.Type.op_Inequality(_ValueType, typeFromHandle) //(Type left, Type right)

		if (boolean == False)

		    if (this.IntValue == newValue)
		    else

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		        this._ValueType = typeFromHandle2
		    endif
            
		    this.IntValue = newValue
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean UpdateValue(System.Single newValue)
		System.Type _ValueType = this._ValueType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = System.Type.op_Inequality(_ValueType, typeFromHandle) //(Type left, Type right)

		if (boolean == False)

		    if (boolean != False)
                goto INSN_180DB2B79
            endif
		else

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    this._ValueType = typeFromHandle2

		    INSN_180DB2B79:
		    this.FloatValue = newValue
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean UpdateValue(StunLocalization.LocalizedKeyValue& newValue)
		System.String string = newValue.Key
		this.Key = string
		System.Type _ValueType = newValue._ValueType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = _ValueType.Equals(typeFromHandle) //(Object obj)

		if (boolean == False)
		    System.Type _ValueType2 = newValue._ValueType

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = _ValueType2.Equals(typeFromHandle2) //(Object obj)

		    if (boolean2 == False)
		        System.Type _ValueType3 = newValue._ValueType

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean3 = _ValueType3.Equals(typeFromHandle3) //(Object obj)

		        if (boolean3 == False)
		            StunLocalization.ObjectValue objectValue = newValue.ObjectValue

		            System.Boolean boolean4 = this.UpdateValue<System.Object>(objectValue) //(T newValue)
		        else

		            System.Boolean boolean5 = this.UpdateValue()
		        else

		            System.Boolean boolean6 = this.UpdateValue()
		        else

		            System.Boolean boolean7 = this.UpdateValue()
		        endif
                
		        return boolean7



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean UpdateValue(T newValue)
		System.Type _ValueType = this._ValueType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Object' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = System.Type.op_Inequality(_ValueType, typeFromHandle) //(Type left, Type right)

		if (boolean == False)

		    if (this.ObjectValue == newValue)
		    else

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Object' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		        this._ValueType = typeFromHandle2
		    endif
            
		    this.ObjectValue = newValue
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.String GetValueString()
		System.Type _ValueType = this._ValueType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = _ValueType.Equals(typeFromHandle) //(Object obj)

		if (boolean == False)
		    System.Type _ValueType2 = this._ValueType

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = _ValueType2.Equals(typeFromHandle2) //(Object obj)

		    if (boolean2 == False)
		        System.Type _ValueType3 = this._ValueType

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean3 = _ValueType3.Equals(typeFromHandle3) //(Object obj)

		        if (boolean3 == False)
		            StunLocalization.ObjectValue objectValue = this.ObjectValue

		            if (objectValue != 0)

		                [instruction error - managed method being called is null]
		                return constant30
		            endif
                    
		            return ""
		        endif
                
		        System.String format = this.FloatValue.Format

		        System.String string = .ToString(format) //(String format)
		        return string
		    endif
            
		    return constant40
		endif
        
		System.String format2 = this.IntValue.Format

		System.String string2 = .ToString(format2) //(String format)
		return string2



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedKeyValue
	System.Boolean UpdateFormat(StunLocalization.LocalizedKeyValue& newValue)
		System.Type _ValueType = newValue._ValueType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = _ValueType.Equals(typeFromHandle) //(Object obj)

		if (boolean != False)
		    System.String format = newValue.IntValue.Format
		    System.String format2 = this.IntValue.Format

		    System.Boolean boolean2 = System.String.op_Inequality(format2, format) //(String a, String b)

		    if (boolean2 != False)
		        System.String format3 = newValue.IntValue.Format
		        this.IntValue.Format = format3
		    else
		        System.Type _ValueType2 = newValue._ValueType

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean3 = _ValueType2.Equals(typeFromHandle2) //(Object obj)

		        if (boolean3 != False)
		            System.String format4 = newValue.FloatValue.Format
		            System.String format5 = this.FloatValue.Format

		            System.Boolean boolean4 = System.String.op_Inequality(format5, format4) //(String a, String b)

		            if (boolean4 != False)
		                System.String format6 = newValue.FloatValue.Format
		                this.FloatValue.Format = format6
		            else
		                ulong local22 = 0
		            endif
                    
		            return local22


