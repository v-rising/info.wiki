Type: ProjectM.FadeToBlackComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ManualFade
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ActiveTimeline
		Type: ProjectM.MinMaxValue
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ManualFadeDurationIn
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ManualFadeDurationOut
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048F3430
		Ram Offset 0x1848f4030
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
		File Offset 0x048F3530
		Ram Offset 0x1848f4130
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
