Type: OnMessageToClientCallbackInfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfoInternal
	System.Object get_ClientData()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfoInternal
	System.IntPtr get_ClientDataAddress()
		return constant1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfoInternal
	System.IntPtr get_ClientHandle()
		System.IntPtr m_ClientHandle = this.m_ClientHandle
		return m_ClientHandle



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfoInternal
	System.Byte[] get_MessageData()
		System.IntPtr m_MessageData = this.m_MessageData

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()
		return local3


