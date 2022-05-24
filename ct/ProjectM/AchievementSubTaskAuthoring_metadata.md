Type: ProjectM.AchievementSubTaskAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: TaskTitle
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ProgressType
		Type: ProjectM.AchievementProgressType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RequiredCompletedCount
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ProgressLinkType
		Type: ProjectM.AchievementProgressLinkType
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PrefabReference
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x38
		Has Default: False

	Field: TechReference
		Type: ProjectM.TechDataAsset
		Offset in Defining Type: 0x40
		Has Default: False

	Field: EntityCategory
		Type: ProjectM.EntityCategory
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Condition
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DivideVisualsBy100
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022E42C0
		Ram Offset 0x1822e54c0
		Virtual Method Slot: 4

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
		File Offset 0x022E4470
		Ram Offset 0x1822e5670
		Virtual Method Slot: 65535
