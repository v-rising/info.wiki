Type: Steamworks.CallbackDispatcher:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: m_registeredCallbacks
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: m_registeredGameServerCallbacks
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: m_registeredCallResults
		Type: System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: m_sync
		Type: System.Object
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: m_pCallbackMsg
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: m_initCount
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Method: ExceptionHandler:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0374F1F0
		Ram Offset 0x18374fdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: System.Exception
			Default Value: 
	Method: get_IsInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037515F0
		Ram Offset 0x1837521f0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0374F250
		Ram Offset 0x18374fe50
		Virtual Method Slot: 65535

	Method: Shutdown:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03750610
		Ram Offset 0x183751210
		Virtual Method Slot: 65535

	Method: Register:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0374F700
		Ram Offset 0x183750300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cb
			Type: Steamworks.Callback
			Default Value: 
	Method: Register:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0374F4A0
		Ram Offset 0x1837500a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asyncCall
			Type: Steamworks.SteamAPICall_t
			Default Value: 
		Parameter 1:
			Name: cr
			Type: Steamworks.CallResult
			Default Value: 
	Method: Unregister:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03751290
		Ram Offset 0x183751e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cb
			Type: Steamworks.Callback
			Default Value: 
	Method: Unregister:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x03751040
		Ram Offset 0x183751c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asyncCall
			Type: Steamworks.SteamAPICall_t
			Default Value: 
		Parameter 1:
			Name: cr
			Type: Steamworks.CallResult
			Default Value: 
	Method: UnregisterAll:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03750790
		Ram Offset 0x183751390
		Virtual Method Slot: 65535

	Method: RunFrame:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0374F940
		Ram Offset 0x183750540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isGameServer
			Type: System.Boolean
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037514A0
		Ram Offset 0x1837520a0
		Virtual Method Slot: 65535
