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
		File Offset 0x022A6DF0
		Ram Offset 0x1822a7ff0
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
		File Offset 0x022A6810
		Ram Offset 0x1822a7a10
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
		File Offset 0x022A6CC0
		Ram Offset 0x1822a7ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entrySessionId
			Type: System.String
			Default Value: 
	Method: RemoveFromHistory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A6AB0
		Ram Offset 0x1822a7cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sessionId
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A72A0
		Ram Offset 0x1822a84a0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022A71D0
		Ram Offset 0x1822a83d0
		Virtual Method Slot: 65535
