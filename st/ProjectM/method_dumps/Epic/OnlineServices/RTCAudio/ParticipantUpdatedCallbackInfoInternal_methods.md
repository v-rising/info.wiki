Type: ParticipantUpdatedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal
	System.String get_RoomName()
		System.IntPtr m_RoomName = this.m_RoomName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_ParticipantId()
		System.IntPtr m_ParticipantId = this.m_ParticipantId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal
	System.Boolean get_Speaking()
		System.Int32 m_Speaking = this.m_Speaking

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal
	Epic.OnlineServices.RTCAudio.RTCAudioStatus get_AudioStatus()
		Epic.OnlineServices.RTCAudio.RTCAudioStatus m_AudioStatus = this.m_AudioStatus
		return m_AudioStatus


