Type: ProjectM.Network.ServerLoadProgress:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: NumOfLoaded
		Type: System.UInt16
		Offset in Defining Type: 0x0
		Has Default: False

	Field: NumOfRequested
		Type: System.UInt16
		Offset in Defining Type: 0x2
		Has Default: False

	Field: IsLoadingGameData
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02120FB0
		Ram Offset 0x1821221b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferOut
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02120F00
		Ram Offset 0x182122100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: serverLoadProgress
			Type: ProjectM.Network.ServerLoadProgress
			Default Value: 