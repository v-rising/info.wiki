Type: ProjectM.TransformBuffTargetOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TargetPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: KeepHealth
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: IgnoreDefaultSpawnBuff
		Type: System.Boolean
		Offset in Defining Type: 0x41
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781E40
		Ram Offset 0x184782a40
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04781FA0
		Ram Offset 0x184782ba0
		Virtual Method Slot: 65535
