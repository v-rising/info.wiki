Type: AudioBeforeRenderCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal
	System.String get_RoomName()
		System.IntPtr m_RoomName = this.m_RoomName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal
	Epic.OnlineServices.RTCAudio.AudioBuffer get_Buffer()
		System.IntPtr m_Buffer = this.m_Buffer

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTCAudio.AudioBufferInternal, Epic.OnlineServices.RTCAudio.AudioBuffer>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_ParticipantId()
		System.IntPtr m_ParticipantId = this.m_ParticipantId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2


