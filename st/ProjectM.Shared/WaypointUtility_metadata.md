Type: ProjectM.WaypointUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: IsWaypointUnlocked:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FEAAA0
		Ram Offset 0x180feb6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: waypoint
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getUnlockedWaypoints
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement>
			Default Value: 
		Parameter 3:
			Name: getWaypoint
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint>
			Default Value: 
		Parameter 4:
			Name: serverDebugSettings
			Type: ProjectM.SyncedServerDebugSettings
			Default Value: 
		Parameter 5:
			Name: balanceSettings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
	Method: IsWaypointUnlocked:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FEAC90
		Ram Offset 0x180feb890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: waypoint
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: serverDebugSettings
			Type: ProjectM.SyncedServerDebugSettings
			Default Value: 
		Parameter 4:
			Name: balanceSettings
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 