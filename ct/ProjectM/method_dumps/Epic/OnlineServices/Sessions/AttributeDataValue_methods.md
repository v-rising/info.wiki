Type: AttributeDataValue


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Nullable`1<System.Int64> get_AsInt64()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Nullable`1<System.Int64>, Epic.OnlineServices.AttributeType>()
		this. = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Void set_AsInt64(System.Nullable`1<System.Int64> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Nullable`1<System.Int64>, Epic.OnlineServices.AttributeType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Nullable`1<System.Double> get_AsDouble()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Nullable`1<System.Double>, Epic.OnlineServices.AttributeType>()
		this. = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Void set_AsDouble(System.Nullable`1<System.Double> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Nullable`1<System.Double>, Epic.OnlineServices.AttributeType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Nullable`1<System.Boolean> get_AsBool()
		ulong local1 = 0
		System.Nullable`1<System.Boolean> m_AsBool = this.m_AsBool
		Epic.OnlineServices.AttributeType m_ValueType = this.m_ValueType
		System.Int32 local6 = m_ValueType.value__

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Nullable`1<System.Boolean>, Epic.OnlineServices.AttributeType>()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Void set_AsBool(System.Nullable`1<System.Boolean> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Nullable`1<System.Boolean>, Epic.OnlineServices.AttributeType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.String get_AsUtf8()
		System.String m_AsUtf8 = this.m_AsUtf8
		Epic.OnlineServices.AttributeType m_ValueType = this.m_ValueType
		System.Int32 local5 = m_ValueType.value__

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.String, Epic.OnlineServices.AttributeType>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Void set_AsUtf8(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String, Epic.OnlineServices.AttributeType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	Epic.OnlineServices.AttributeType get_ValueType()
		Epic.OnlineServices.AttributeType m_ValueType = this.m_ValueType
		return m_ValueType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Void set_ValueType(Epic.OnlineServices.AttributeType value)
		this.m_ValueType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	static Epic.OnlineServices.Sessions.AttributeDataValue op_Implicit(System.Int64 value)
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()
		ulong local3 = 0

		..ctor(value) //(T value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Nullable`1<System.Int64>, Epic.OnlineServices.AttributeType>()
		return attributeDataValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	static Epic.OnlineServices.Sessions.AttributeDataValue op_Implicit(System.Double value)
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()
		ulong local2 = 0

		attributeDataValue..ctor()
		ulong local3 = 0

		..ctor(local2) //(T value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Nullable`1<System.Double>, Epic.OnlineServices.AttributeType>()
		return attributeDataValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	static Epic.OnlineServices.Sessions.AttributeDataValue op_Implicit(System.Boolean value)
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()
		ulong local3 = 0

		..ctor(value) //(T value)

		attributeDataValue.AsBool = local3
		return attributeDataValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	static Epic.OnlineServices.Sessions.AttributeDataValue op_Implicit(System.String value)
		Epic.OnlineServices.Sessions.AttributeDataValue attributeDataValue = new Epic.OnlineServices.Sessions.AttributeDataValue()

		attributeDataValue..ctor()

		attributeDataValue.AsUtf8 = value
		return attributeDataValue
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Sessions.AttributeDataValueInternal> other)

		if ( != 0)

		    T value = .Value
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Int64, Epic.OnlineServices.AttributeType>()
		    ulong local6 = 0
		    System.Int32 1 = 1

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet<System.Nullable`1<System.Int64>, Epic.OnlineServices.AttributeType>()

		    T value2 = .Value
		    ulong local10 = 0

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<System.Double, Epic.OnlineServices.AttributeType>()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet<System.Nullable`1<System.Double>, Epic.OnlineServices.AttributeType>()

		    T value3 = .Value

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AttributeType>()

		    this.AsBool = other

		    T value4 = this.Value

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AttributeType>()

		    this.set_AsUtf8()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1822D6143
            endif
		endif
        

		this.Set()
		return

		INSN_1822D6143:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValue
	System.Void .ctor()

		base..ctor()
		return


