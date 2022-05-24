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
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032E4B50
		Ram Offset 0x1832e5d50
		Virtual Method Slot: 65535

	Method: AddPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032E4520
		Ram Offset 0x1832e5720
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
		File Offset 0x032E4680
		Ram Offset 0x1832e5880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxCountInGroup
			Type: System.Int32
			Default Value: 