Type: ProjectM.Gameplay.Scripting.Script_Slashers_DashHit_DataServer:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SpellDamageImpact
		Type: ProjectM.DealDamageParameters
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ImpactSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x74
		Has Default: False

	Field: DashReturn
		Type: System.Boolean
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HitFilter
		Type: ProjectM.Scripting.HitFilter
		Offset in Defining Type: 0x79
		Has Default: False
