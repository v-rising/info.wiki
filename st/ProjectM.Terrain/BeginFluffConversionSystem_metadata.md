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
		File Offset 0x01802940
		Ram Offset 0x181803540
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
		File Offset 0x0111A000
		Ram Offset 0x18111ac00
		Virtual Method Slot: 5

	Method: ClearFluffContexts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01802A60
		Ram Offset 0x181803660
		Virtual Method Slot: 65535

	Method: DeclareReferencedPrefabs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01802BE0
		Ram Offset 0x1818037e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
