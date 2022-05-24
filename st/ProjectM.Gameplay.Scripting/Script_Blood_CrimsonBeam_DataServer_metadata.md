Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: TickRate
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: DamageParameters
		Type: ProjectM.DealDamageParameters
		Offset in Defining Type: 0x4
		Has Default: False

	Field: HealParameters
		Type: ProjectM.HealUtility/DealHealingParameters
		Offset in Defining Type: 0x74
		Has Default: False

	Field: TickEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x84
		Has Default: False

	Field: SelfHealParameters
		Type: ProjectM.HealUtility/DealHealingParameters
		Offset in Defining Type: 0x8C
		Has Default: False
