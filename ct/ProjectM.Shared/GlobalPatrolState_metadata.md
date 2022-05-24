Type: ProjectM.GlobalPatrolState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.GlobalPatrolState/Initialized

	Field: CurrentBusStopIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TargetBusStopIndex
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: PathRequestEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PatrolType
		Type: ProjectM.GlobalPatrolType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Direction
		Type: ProjectM.GlobalPatrolDirection
		Offset in Defining Type: 0x14
		Has Default: False
