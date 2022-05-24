Type: RegisterPlayersCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfoInternal
	Epic.OnlineServices.Result get_ResultCode()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfoInternal
	System.Object get_ClientData()
		System.IntPtr m_ClientData = this.m_ClientData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(m_ClientData, local2) //(IntPtr source, Object& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		System.IntPtr m_ClientData = this.m_ClientData
		return m_ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfoInternal
	Epic.OnlineServices.ProductUserId[] get_RegisteredPlayers()
		System.IntPtr m_RegisteredPlayers = this.m_RegisteredPlayers

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGetHandle<Epic.OnlineServices.ProductUserId>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfoInternal
	Epic.OnlineServices.ProductUserId[] get_SanctionedPlayers()
		System.IntPtr m_SanctionedPlayers = this.m_SanctionedPlayers

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGetHandle<Epic.OnlineServices.ProductUserId>()
		return local3


