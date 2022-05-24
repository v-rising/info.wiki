Type: Stunlock.Network.Steam.Wrapper.SteamDCReasons:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _SteamReasonConversion
		Type: System.Collections.Generic.Dictionary`2<System.Int32,Stunlock.Network.ConnectionStatusChangeReason>
		Offset in Defining Type: 0x82BD6
		Has Default: False

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D78B50
		Ram Offset 0x185d79d50
		Virtual Method Slot: 65535

	Method: BindReason:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D78A10
		Ram Offset 0x185d79c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetReason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
		Parameter 1:
			Name: steamReason
			Type: Steamworks.ESteamNetConnectionEnd
			Default Value: 
	Method: NetToSteamDCReason:
		Accessibility: Public
		Return Type: Steamworks.ESteamNetConnectionEnd
		File Offset 0x05D78AA0
		Ram Offset 0x185d79ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: SteamToNetDCReason:
		Accessibility: Public
		Return Type: Stunlock.Network.ConnectionStatusChangeReason
		File Offset 0x05D78AB0
		Ram Offset 0x185d79cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: Steamworks.ESteamNetConnectionEnd
			Default Value: 