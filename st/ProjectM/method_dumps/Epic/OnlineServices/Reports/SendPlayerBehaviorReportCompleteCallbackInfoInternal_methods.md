Type: SendPlayerBehaviorReportCompleteCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportCompleteCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportCompleteCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Reports.SendPlayerBehaviorReportCompleteCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData


