Type: ProjectM.RecipeDataComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		UnityEngine.ISerializationCallbackReceiver

	Nested Types:
		ProjectM.RecipeDataComponent/OutputEntryArray
		ProjectM.RecipeDataComponent/RequirementEntryArray
		ProjectM.RecipeDataComponent/RecipeRequirement
		ProjectM.RecipeDataComponent/RecipeOutputEntry

	Field: OutputItems
		Type: ProjectM.RecipeDataComponent/OutputEntryArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Requirements
		Type: ProjectM.RecipeDataComponent/RequirementEntryArray
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CraftDuration
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HudSortingOrder
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: AlwaysUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FD0B0
		Ram Offset 0x1849fdcb0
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
	Method: OnBeforeSerialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

	Method: OnAfterDeserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FD530
		Ram Offset 0x1849fe130
		Virtual Method Slot: 65535
