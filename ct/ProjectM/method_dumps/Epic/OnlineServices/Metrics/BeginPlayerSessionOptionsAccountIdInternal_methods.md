Type: BeginPlayerSessionOptionsAccountIdInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal
	Epic.OnlineServices.EpicAccountId get_Epic()
		System.IntPtr m_Epic = this.m_Epic

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId, Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal
	System.Void set_Epic(Epic.OnlineServices.EpicAccountId value)
		  = this.

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal
	System.String get_External()
		System.IntPtr m_Epic = this.m_Epic

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal
	System.Void set_External(System.String value)
		  = this.

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal
	System.Void Set(Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountId other)

		if (other != 0)
		    Epic.OnlineServices.EpicAccountId m_Epic = other.m_Epic
		    Epic.OnlineServices.Metrics.MetricsAccountIdType m_AccountIdType = other.m_AccountIdType
		    System.Int32 local7 = m_AccountIdType.value__

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId, Epic.OnlineServices.Metrics.MetricsAccountIdType>()

		    this.set_Epic()
		    System.String m_External = other.m_External
		    Epic.OnlineServices.Metrics.MetricsAccountIdType m_AccountIdType2 = other.m_AccountIdType
		    System.Int32 local14 = m_AccountIdType2.value__

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<System.String, Epic.OnlineServices.Metrics.MetricsAccountIdType>()

		    this.set_External()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Metrics.BeginPlayerSessionOptionsAccountIdInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose<Epic.OnlineServices.Metrics.MetricsAccountIdType>()
		return


