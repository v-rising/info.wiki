Type: OnMessageToServerCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInfoInternal
	System.Byte[] get_MessageData()
		System.IntPtr m_MessageData = this.m_MessageData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()
		return local3


