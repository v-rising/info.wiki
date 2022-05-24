Type: ProjectM.Terrain.BeginFluffConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Field: FluffConversionContexts
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.FluffConversionContext>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: AddTerrainChunkBindng:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D1880
		Ram Offset 0x1832d2a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
		Parameter 1:
			Name: fluffParent
			Type: ProjectM.Terrain.SurfaceFluffParentAuthoring
			Default Value: 
		Parameter 2:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02A2B4A0
		Ram Offset 0x182a2c6a0
		Virtual Method Slot: 5

	Method: ClearFluffContexts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D19A0
		Ram Offset 0x1832d2ba0
		Virtual Method Slot: 65535

	Method: DeclareReferencedPrefabs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fluffParent
			Type: ProjectM.Terrain.SurfaceFluffParentAuthoring
			Default Value: 
		Parameter 1:
			Name: referencedPrefabs
			Type: System.Collections.Generic.List`1<UnityEngine.GameObject>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D1B20
		Ram Offset 0x1832d2d20
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
