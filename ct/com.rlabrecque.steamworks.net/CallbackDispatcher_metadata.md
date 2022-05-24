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
		File Offset 0x04F0A160
		Ram Offset 0x184f0b360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: System.Exception
			Default Value: 
	Method: get_IsInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F0C560
		Ram Offset 0x184f0d760
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04F0A1C0
		Ram Offset 0x184f0b3c0
		Virtual Method Slot: 65535

	Method: Shutdown:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04F0B580
		Ram Offset 0x184f0c780
		Virtual Method Slot: 65535

	Method: Register:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04F0A670
		Ram Offset 0x184f0b870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cb
			Type: Steamworks.Callback
			Default Value: 
	Method: Register:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04F0A410
		Ram Offset 0x184f0b610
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
		File Offset 0x04F0C200
		Ram Offset 0x184f0d400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cb
			Type: Steamworks.Callback
			Default Value: 
	Method: Unregister:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04F0BFB0
		Ram Offset 0x184f0d1b0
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
		File Offset 0x04F0B700
		Ram Offset 0x184f0c900
		Virtual Method Slot: 65535

	Method: RunFrame:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04F0A8B0
		Ram Offset 0x184f0bab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isGameServer
			Type: System.Boolean
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F0C410
		Ram Offset 0x184f0d610
		Virtual Method Slot: 65535
