Type: ProjectM.Terrain.ChunkSurfaceAndBrush:
	Base Class: 
		System.Object

	Interfaces:
		System.IEquatable`1<ProjectM.Terrain.ChunkSurfaceAndBrush>

	Field: Surface
		Type: ProjectM.Terrain.ChunkSurface
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SurfaceBrush
		Type: ProjectM.Terrain.ChunkSurfaceBrush
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0060EA90
		Ram Offset 0x18060f690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: surface
			Type: ProjectM.Terrain.ChunkSurface
			Default Value: 
		Parameter 1:
			Name: surfaceBrush
			Type: ProjectM.Terrain.ChunkSurfaceBrush
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01809360
		Ram Offset 0x181809f60
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018093F0
		Ram Offset 0x181809ff0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.ChunkSurfaceAndBrush
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018094F0
		Ram Offset 0x18180a0f0
		Virtual Method Slot: 2

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018093F0
		Ram Offset 0x181809ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lhs
			Type: ProjectM.Terrain.ChunkSurfaceAndBrush
			Default Value: 
		Parameter 1:
			Name: rhs
			Type: ProjectM.Terrain.ChunkSurfaceAndBrush
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01809690
		Ram Offset 0x18180a290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lhs
			Type: ProjectM.Terrain.ChunkSurfaceAndBrush
			Default Value: 
		Parameter 1:
			Name: rhs
			Type: ProjectM.Terrain.ChunkSurfaceAndBrush
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01809400
		Ram Offset 0x18180a000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lhs
			Type: ProjectM.Terrain.ChunkSurfaceAndBrush
			Default Value: 
		Parameter 1:
			Name: rhs
			Type: ProjectM.Terrain.ChunkSurfaceAndBrush
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018095F0
		Ram Offset 0x18180a1f0
		Virtual Method Slot: 65535
