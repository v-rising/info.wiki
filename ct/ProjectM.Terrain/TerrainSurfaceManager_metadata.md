Type: ProjectM.Terrain.TerrainSurfaceManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _ChunkSurfaces
		Type: ProjectM.Terrain.ChunkSurface[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SurfaceDatas
		Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkSurfaceData>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: GetSurfaceDefinitions:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkSurfaceData>
		File Offset 0x0109A1C0
		Ram Offset 0x18109b3c0
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02A2CE10
		Ram Offset 0x182a2e010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: surfacePalette
			Type: SurfacePalette
			Default Value: 
	Method: GetSurfacesByType:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkSurface[]
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A2D230
		Ram Offset 0x182a2e430
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A2D2C0
		Ram Offset 0x182a2e4c0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
