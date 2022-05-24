Type: PromoteMemberCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.PromoteMemberCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.PromoteMemberCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.PromoteMemberCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.PromoteMemberCallbackInfoInternal
	System.String get_LobbyId()
		System.IntPtr m_LobbyId = this.m_LobbyId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2


