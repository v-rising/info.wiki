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
		File Offset 0x027DE580
		Ram Offset 0x1827df780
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
		File Offset 0x027DE9C0
		Ram Offset 0x1827dfbc0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
