Type: ProjectM.Terrain.Grouper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Terrain.Grouper/Point

	Field: <Groups>k__BackingField
		Type: System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_Groups:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Collections.Generic.List`1<ProjectM.Terrain.Grouper/Point>>
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01815CC0
		Ram Offset 0x1818168c0
		Virtual Method Slot: 65535

	Method: AddPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01815690
		Ram Offset 0x181816290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: PerformGrouping:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018157F0
		Ram Offset 0x1818163f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxCountInGroup
			Type: System.Int32
			Default Value: 