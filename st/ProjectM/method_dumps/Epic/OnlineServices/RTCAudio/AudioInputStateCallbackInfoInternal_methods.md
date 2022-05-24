Type: AudioInputStateCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfoInternal
	Epic.OnlineServices.ProductUserId get_LocalUserId()
		System.IntPtr m_LocalUserId = this.m_LocalUserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfoInternal
	System.String get_RoomName()
		System.IntPtr m_RoomName = this.m_RoomName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfoInternal
	Epic.OnlineServices.RTCAudio.RTCAudioInputStatus get_Status()
		Epic.OnlineServices.RTCAudio.RTCAudioInputStatus m_Status = this.m_Status
		return m_Status


