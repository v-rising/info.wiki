Type: EndPlayerSessionOptionsAccountId


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	Epic.OnlineServices.Metrics.MetricsAccountIdType get_AccountIdType()
		Epic.OnlineServices.Metrics.MetricsAccountIdType m_AccountIdType = this.m_AccountIdType
		return m_AccountIdType



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	System.Void set_AccountIdType(Epic.OnlineServices.Metrics.MetricsAccountIdType value)
		this.m_AccountIdType = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	Epic.OnlineServices.EpicAccountId get_Epic()
		Epic.OnlineServices.EpicAccountId m_Epic = this.m_Epic
		Epic.OnlineServices.Metrics.MetricsAccountIdType m_AccountIdType = this.m_AccountIdType
		System.Int32 local6 = m_AccountIdType.value__

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId, Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	System.Void set_Epic(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.EpicAccountId, Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	System.String get_External()
		System.String m_External = this.m_External
		Epic.OnlineServices.Metrics.MetricsAccountIdType m_AccountIdType = this.m_AccountIdType
		System.Int32 local5 = m_AccountIdType.value__

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.String, Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	System.Void set_External(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<System.String, Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	static Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId op_Implicit(Epic.OnlineServices.EpicAccountId value)
		Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId endPlayerSessionOptionsAccountId = new Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId()

		endPlayerSessionOptionsAccountId..ctor()

		endPlayerSessionOptionsAccountId.Epic = value
		return endPlayerSessionOptionsAccountId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	static Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId op_Implicit(System.String value)
		Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId endPlayerSessionOptionsAccountId = new Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId()

		endPlayerSessionOptionsAccountId..ctor()

		endPlayerSessionOptionsAccountId.External = value
		return endPlayerSessionOptionsAccountId
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountIdInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId, Epic.OnlineServices.Metrics.MetricsAccountIdType>()

		    this.set_Epic()

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Metrics.MetricsAccountIdType>()

		    this.set_External()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184A359B0
            endif
		endif
        

		T value = .Value
		  = .
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId, Epic.OnlineServices.Metrics.MetricsAccountIdType>()

		this.set_Epic()

		T value2 = this.Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Metrics.MetricsAccountIdType>()

		this.set_External()
		return

		INSN_184A359B0:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.EndPlayerSessionOptionsAccountId
	System.Void .ctor()

		base..ctor()
		return


