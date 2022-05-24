Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster/Server

	Field: ClusterPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ClusterAsset
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OffsetAngle
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: RandomAngle
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: IndividualRandom
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: UseAimDirection
		Type: System.Boolean
		Offset in Defining Type: 0x35
		Has Default: False

	Field: AlwaysMaxRange
		Type: System.Boolean
		Offset in Defining Type: 0x36
		Has Default: False

	Field: OnSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x37
		Has Default: False

	Field: OnDestroy
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D40670
		Ram Offset 0x180d41270
		Virtual Method Slot: 7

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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D40970
		Ram Offset 0x180d41570
		Virtual Method Slot: 65535
