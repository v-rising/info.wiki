Type: ProjectM.Terrain.RoadPathfindingRequest:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Start
		Type: ProjectM.Terrain.BusStopId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: End
		Type: ProjectM.Terrain.BusStopId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Status
		Type: ProjectM.Terrain.RoadPathRequestStatus
		Offset in Defining Type: 0x30
		Has Default: False

	Field: WeightSettingOwner
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x34
		Has Default: False

	Field: SolverResult
		Type: ProjectM.Terrain.RoadPathfinding/SolverResult
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.Terrain.RoadPathfindingRequest
		File Offset 0x02BDD9A0
		Ram Offset 0x182bdeba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: weightSettingOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: start
			Type: ProjectM.Terrain.BusStopId
			Default Value: 
		Parameter 2:
			Name: end
			Type: ProjectM.Terrain.BusStopId
			Default Value: 