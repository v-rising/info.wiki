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
		File Offset 0x00EA9F70
		Ram Offset 0x180eaab70
		Virtual Method Slot: 65535

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0111B990
		Ram Offset 0x18111c590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: surfacePalette
			Type: SurfacePalette
			Default Value: 
	Method: GetSurfacesByType:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkSurface[]
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0111BDB0
		Ram Offset 0x18111c9b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0111BE40
		Ram Offset 0x18111ca40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
