Type: ProjectM.Gameplay.Scripting.Script_Buff_Shapeshift_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ShapeshiftModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RotateTowardsMovementModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: BloodDrainValue
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BloodDrainModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: OnStatChangedListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RemoveOnDamageTaken
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DestroyOnAbilityEnd
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False
