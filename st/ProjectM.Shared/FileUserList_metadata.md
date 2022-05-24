Type: ProjectM.FileUserList:
	Base Class: 
		System.Object

	Interfaces:
		System.Collections.Generic.IEnumerable`1<System.UInt64>
		System.Collections.IEnumerable

	Nested Types:
		ProjectM.FileUserList/<>c

	Field: _Set
		Type: System.Collections.Generic.HashSet`1<System.UInt64>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _FileInfo
		Type: System.IO.FileInfo
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B173B0
		Ram Offset 0x184b17fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B16EE0
		Ram Offset 0x184b17ae0
		Virtual Method Slot: 65535

	Method: Save:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B17180
		Ram Offset 0x184b17d80
		Virtual Method Slot: 65535

	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B16D70
		Ram Offset 0x184b17970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: System.UInt64
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B17120
		Ram Offset 0x184b17d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: System.UInt64
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B16DD0
		Ram Offset 0x184b179d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: System.UInt64
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<System.UInt64>
		File Offset 0x04B16E30
		Ram Offset 0x184b17a30
		Virtual Method Slot: 4

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x04B16E30
		Ram Offset 0x184b17a30
		Virtual Method Slot: 5
