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
		File Offset 0x00EA2850
		Ram Offset 0x180ea3450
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
		File Offset 0x00EA2EA0
		Ram Offset 0x180ea3aa0
		Virtual Method Slot: 65535

	Method: IsFleeing:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00EA2D60
		Ram Offset 0x180ea3960
		Virtual Method Slot: 65535

	Method: AddMiscAiGameplayData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00EA2540
		Ram Offset 0x180ea3140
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
		File Offset 0x00EA2D00
		Ram Offset 0x180ea3900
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

	Method: <Convert>g__GetSettingsPrefabGuid|11_0:
		Accessibility: Assembly
		Return Type: ProjectM.PrefabGUID
		File Offset 0x00EA3030
		Ram Offset 0x180ea3c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: asset
			Type: ProjectM.Unit_StatsSettings_Asset
			Default Value: 