Type: OnQueryNATTypeCompleteInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfoInternal
	Epic.OnlineServices.P2P.NATType get_NATType()
		Epic.OnlineServices.P2P.NATType m_NATType = this.m_NATType
		return m_NATType


