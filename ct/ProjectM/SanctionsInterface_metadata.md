Type: Epic.OnlineServices.Sanctions.SanctionsInterface:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: CopyplayersanctionbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: GetplayersanctioncountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: PlayersanctionApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: QueryactiveplayersanctionsApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: CopyPlayerSanctionByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02E59AD0
		Ram Offset 0x182e5acd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outSanction
			Type: Epic.OnlineServices.Sanctions.PlayerSanction
			Default Value: 
	Method: GetPlayerSanctionCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x02E59BD0
		Ram Offset 0x182e5add0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sanctions.GetPlayerSanctionCountOptions
			Default Value: 
	Method: QueryActivePlayerSanctions:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E59D20
		Ram Offset 0x182e5af20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsOptions
			Default Value: 
		Parameter 1:
			Name: clientData
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: completionDelegate
			Type: Epic.OnlineServices.Sanctions.OnQueryActivePlayerSanctionsCallback
			Default Value: 
	Method: OnQueryActivePlayerSanctionsCallbackInternalImplementation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02E59C80
		Ram Offset 0x182e5ae80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.IntPtr
			Default Value: 