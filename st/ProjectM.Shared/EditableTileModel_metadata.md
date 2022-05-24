Type: ProjectM.EditableTileModel:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: CurrentEditor
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IsEdited
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Field: IsDismantling
		Type: System.Boolean
		Offset in Defining Type: 0xD
		Has Default: False

	Field: IsRepairing
		Type: System.Boolean
		Offset in Defining Type: 0xE
		Has Default: False

	Field: DismantleAbility
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PlaceAbility
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x14
		Has Default: False

	Field: RepairAbility
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CanRotateDuringBuild
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: CanMoveAfterBuild
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: CanRotateAfterBuild
		Type: System.Boolean
		Offset in Defining Type: 0x1E
		Has Default: False

	Field: CanDismantle
		Type: System.Boolean
		Offset in Defining Type: 0x1F
		Has Default: False

	Field: CanRepair
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False
