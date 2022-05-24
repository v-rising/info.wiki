Type: Stunlock.Network.Steam.Wrapper.SteamDCReasons:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _SteamReasonConversion
		Type: System.Collections.Generic.Dictionary`2<System.Int32,Stunlock.Network.ConnectionStatusChangeReason>
		Offset in Defining Type: 0x2D858F
		Has Default: False

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446F5A0
		Ram Offset 0x1844701a0
		Virtual Method Slot: 65535

	Method: BindReason:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446F460
		Ram Offset 0x184470060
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
		File Offset 0x0446F4F0
		Ram Offset 0x1844700f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: Stunlock.Network.ConnectionStatusChangeReason
			Default Value: 
	Method: SteamToNetDCReason:
		Accessibility: Public
		Return Type: Stunlock.Network.ConnectionStatusChangeReason
		File Offset 0x0446F500
		Ram Offset 0x184470100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: reason
			Type: Steamworks.ESteamNetConnectionEnd
			Default Value: 