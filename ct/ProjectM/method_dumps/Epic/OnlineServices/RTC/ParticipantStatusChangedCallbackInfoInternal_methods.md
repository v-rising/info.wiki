Type: ParticipantStatusChangedCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal
	System.String get_RoomName()
		System.IntPtr m_RoomName = this.m_RoomName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_ParticipantId()
		System.IntPtr m_ParticipantId = this.m_ParticipantId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal
	Epic.OnlineServices.RTC.RTCParticipantStatus get_ParticipantStatus()
		Epic.OnlineServices.RTC.RTCParticipantStatus m_ParticipantStatus = this.m_ParticipantStatus
		return m_ParticipantStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal
	Epic.OnlineServices.RTC.ParticipantMetadata[] get_ParticipantMetadata()
		System.IntPtr m_ParticipantMetadata = this.m_ParticipantMetadata

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTC.ParticipantMetadataInternal, Epic.OnlineServices.RTC.ParticipantMetadata>()
		return local3


