Type: ProjectM.CastTimeComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: CastTime
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PostCastTime
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: HideCastBar
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HoldToCast
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047C1460
		Ram Offset 0x1847c2060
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
		File Offset 0x047C1510
		Ram Offset 0x1847c2110
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047C1570
		Ram Offset 0x1847c2170
		Virtual Method Slot: 65535
