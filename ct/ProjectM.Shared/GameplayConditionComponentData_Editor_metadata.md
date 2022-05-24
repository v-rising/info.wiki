Type: ProjectM.GameplayConditionComponentData_Editor:
	Base Class: 
		System.Object

	Interfaces:

	Field: ConditionSource
		Type: ProjectM.ConditionSource
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ConditionType
		Type: ProjectM.ConditionTypes
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ConditionTarget
		Type: ProjectM.ConditionTarget
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FloatValue
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: BoolValue
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: IntValue
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: PrefabReferenceValue
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DayTimeSpan
		Type: ProjectM.WeakAssetReference`1<ProjectM.DayTimeSpanSettings>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TechReferenceValue
		Type: ProjectM.WeakAssetReference`1<UnityEngine.Object>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: EntityCategoryValue
		Type: ProjectM.EntityCategory
		Offset in Defining Type: 0x40
		Has Default: False

	Field: WeaponTypeValue
		Type: ProjectM.WeaponType
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MaterialCategoryValue
		Type: ProjectM.MaterialCategory
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: ItemCategory
		Type: System.Int64
		Offset in Defining Type: 0x50
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C1180
		Ram Offset 0x1833c2380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.GameplayCondition>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
