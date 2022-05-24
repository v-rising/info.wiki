Type: JoinGameAcceptedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfoInternal
	System.String get_JoinInfo()
		System.IntPtr m_JoinInfo = this.m_JoinInfo

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfoInternal
	Epic.OnlineServices.EpicAccountId get_TargetUserId()
		System.IntPtr m_TargetUserId = this.m_TargetUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfoInternal
	System.UInt64 get_UiEventId()
		System.UInt64 m_UiEventId = this.m_UiEventId
		return m_UiEventId


