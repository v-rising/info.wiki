Type: ProjectM.AiMoveComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MovePattern
		Type: ProjectM.AiMovePattern
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CircleLookAtTarget
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: CircleChangeDirectionFrequencyMin
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: CircleChangeDirectionFrequencyMax
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CircleCurveInRange
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x24
		Has Default: False

	Field: CircleCurveOutOfRange
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: TargetMinDistance
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: TargetGoalDistance
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: TargetGoalDistanceOuter
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: TargetMaxDistance
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: UltraHighPriority
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0268C0D0
		Ram Offset 0x18268d2d0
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
	Method: ShouldAlertAllies:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0268C720
		Ram Offset 0x18268d920
		Virtual Method Slot: 65535

	Method: IsFleeing:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0268C5E0
		Ram Offset 0x18268d7e0
		Virtual Method Slot: 65535

	Method: AddMiscAiGameplayData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0268BDC0
		Ram Offset 0x18268cfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0268C580
		Ram Offset 0x18268d780
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535

	Method: <Convert>g__GetSettingsPrefabGuid|11_0:
		Accessibility: Assembly
		Return Type: ProjectM.PrefabGUID
		File Offset 0x0268C8B0
		Ram Offset 0x18268dab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asset
			Type: ProjectM.Unit_StatsSettings_Asset
			Default Value: 