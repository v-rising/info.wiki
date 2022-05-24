Type: QueryAgeGateCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfoInternal
	System.String get_CountryCode()
		System.IntPtr m_CountryCode = this.m_CountryCode

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.QueryAgeGateCallbackInfoInternal
	System.UInt32 get_AgeOfConsent()
		System.UInt32 m_AgeOfConsent = this.m_AgeOfConsent
		return m_AgeOfConsent


