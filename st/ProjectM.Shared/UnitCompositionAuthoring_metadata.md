Type: ProjectM.UnitCompositionAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: RespawnTime
		Type: ProjectM.UnitRespawnSettings
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DefaultFormation
		Type: ProjectM.UnitFormationAuthoring
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: ProjectM.UnitCompositionId
		File Offset 0x00FE1E20
		Ram Offset 0x180fe2a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: timeRequirementOverride
			Type: ProjectM.DayTimeSpanSettings
			Default Value: 
	Method: GetMaxPossibleUnits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FE2260
		Ram Offset 0x180fe2e60
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
