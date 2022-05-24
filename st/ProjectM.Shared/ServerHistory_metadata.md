Type: ProjectM.Shared.ServerHistory:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: FilePath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Entries
		Type: System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PlatformId
		Type: System.UInt64
		Offset in Defining Type: 0x18
		Has Default: False

	Method: TryGetServerHistory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BC3580
		Ram Offset 0x180bc4180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: serverHistory
			Type: ProjectM.Shared.ServerHistory
			Default Value: 
	Method: AddToHistory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC2FD0
		Ram Offset 0x180bc3bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: platformId
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: newEntry
			Type: ProjectM.Shared.ServerHistoryEntry
			Default Value: 
	Method: SessionExists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BC3450
		Ram Offset 0x180bc4050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entrySessionId
			Type: System.String
			Default Value: 
	Method: RemoveFromHistory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC3270
		Ram Offset 0x180bc3e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionId
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC3A30
		Ram Offset 0x180bc4630
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BC3960
		Ram Offset 0x180bc4560
		Virtual Method Slot: 65535
