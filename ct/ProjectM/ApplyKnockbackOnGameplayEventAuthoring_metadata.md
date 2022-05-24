Type: ProjectM.ApplyKnockbackOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CustomKnockbackBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: KnockbackPowerAsset
		Type: ProjectM.KnockbackPowerAsset
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Range
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: RotationAngleOffset
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DirectionType
		Type: ProjectM.KnockbackDirectionType
		Offset in Defining Type: 0x54
		Has Default: False

	Field: TargetType
		Type: ProjectM.KnockbackTargetType
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ModelDirection
		Type: ProjectM.MovementCurveRotationMode
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: UseMinMaxRange
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: MinRangeToTarget
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: MaxRangeToTarget
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Field: CloseRange
		Type: System.Single
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: FarRange
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CD540
		Ram Offset 0x1822ce740
		Virtual Method Slot: 9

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
		File Offset 0x022CDA60
		Ram Offset 0x1822cec60
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: GetHeaderName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022CDA30
		Ram Offset 0x1822cec30
		Virtual Method Slot: 8

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022CDAC0
		Ram Offset 0x1822cecc0
		Virtual Method Slot: 65535
