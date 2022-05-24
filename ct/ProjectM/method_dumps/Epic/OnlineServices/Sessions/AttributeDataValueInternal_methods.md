Type: AttributeDataValueInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Nullable`1<System.Int64> get_AsInt64()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Int64, Epic.OnlineServices.AttributeType>()
		this.m_AsInt64 = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Void set_AsInt64(System.Nullable`1<System.Int64> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Int64, Epic.OnlineServices.AttributeType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Nullable`1<System.Double> get_AsDouble()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Double, Epic.OnlineServices.AttributeType>()
		this.m_AsInt64 = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Void set_AsDouble(System.Nullable`1<System.Double> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.Double, Epic.OnlineServices.AttributeType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Nullable`1<System.Boolean> get_AsBool()
		ulong local1 = 0
		Epic.OnlineServices.AttributeType m_ValueType = this.m_ValueType
		System.Int32 local5 = m_ValueType.value__

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AttributeType>()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Void set_AsBool(System.Nullable`1<System.Boolean> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AttributeType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.String get_AsUtf8()
		Epic.OnlineServices.AttributeType m_ValueType = this.m_ValueType
		System.Int32 local4 = m_ValueType.value__

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.AttributeType>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Void set_AsUtf8(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AttributeType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Void Set(Epic.OnlineServices.Sessions.AttributeDataValue other)

		if (other != 0)
		    ulong local2 = 0
		    System.Nullable`1<System.Int64> m_AsInt64 = other.m_AsInt64
		    Epic.OnlineServices.AttributeType m_ValueType = other.m_ValueType
		    System.Int32 local6 = m_ValueType.value__

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Nullable`1<System.Int64>, Epic.OnlineServices.AttributeType>()

		    this.AsInt64 = local2
		    ulong local9 = 0
		    System.Nullable`1<System.Double> m_AsDouble = other.m_AsDouble
		    Epic.OnlineServices.AttributeType m_ValueType2 = other.m_ValueType
		    System.Int32 local13 = m_ValueType2.value__

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<System.Nullable`1<System.Double>, Epic.OnlineServices.AttributeType>()

		    this.AsDouble = local9
		    ulong local16 = 0
		    System.Nullable`1<System.Boolean> m_AsBool = other.m_AsBool
		    Epic.OnlineServices.AttributeType m_ValueType3 = other.m_ValueType
		    System.Int32 local21 = m_ValueType3.value__

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<System.Nullable`1<System.Boolean>, Epic.OnlineServices.AttributeType>()

		    this.AsBool = local16
		    System.String m_AsUtf8 = other.m_AsUtf8
		    Epic.OnlineServices.AttributeType m_ValueType4 = other.m_ValueType
		    System.Int32 local27 = m_ValueType4.value__

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<System.String, Epic.OnlineServices.AttributeType>()

		    this.AsUtf8 = local16
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.AttributeDataValueInternal
	System.Void Dispose()
		Epic.OnlineServices.AttributeType m_ValueType = this.m_ValueType
		System.Int32 local2 = m_ValueType.value__

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose<Epic.OnlineServices.AttributeType>()
		return


