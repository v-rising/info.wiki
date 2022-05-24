Type: ProjectM.SpellMovementAuthoring:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: CurveXLoops
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: XScale
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: CurveY
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x28
		Has Default: False

	Field: YScale
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD86E0
		Ram Offset 0x180bd92e0
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD87D0
		Ram Offset 0x180bd93d0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD8860
		Ram Offset 0x180bd9460
		Virtual Method Slot: 65535
