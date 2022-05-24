Type: ProjectM.KnockbackComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Range
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RotationMode
		Type: ProjectM.MovementCurveRotationMode
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025803B0
		Ram Offset 0x1825815b0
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
		File Offset 0x02580590
		Ram Offset 0x182581790
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02580610
		Ram Offset 0x182581810
		Virtual Method Slot: 65535
