Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffUnderHealthThreshhold_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: NewBuffEntity
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: HealthFactor
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ThresholdMet
		Type: System.Boolean
		Offset in Defining Type: 0x8
		Has Default: False

	Field: OnDamageTakenListener
		Type: ProjectM.Scripting.ListenerId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: DontTriggerOnDots
		Type: System.Boolean
		Offset in Defining Type: 0x14
		Has Default: False

	Field: DontTriggerInFlight
		Type: System.Boolean
		Offset in Defining Type: 0x15
		Has Default: False

	Field: TriggerSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x18
		Has Default: False
