Type: UnregisterPlayersCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfoInternal
	Epic.OnlineServices.ProductUserId[] get_UnregisteredPlayers()
		System.IntPtr m_UnregisteredPlayers = this.m_UnregisteredPlayers

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGetHandle<Epic.OnlineServices.ProductUserId>()
		return local3


