Type: ProjectM.QueuedWorkstationCraftAction:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: InitiateUser
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RecipeGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ProgressTime
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Status
		Type: ProjectM.CraftingStatus
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ItemsStartIndex
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ItemRequirementsCount
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False
